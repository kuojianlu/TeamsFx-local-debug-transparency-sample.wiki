# TeamsFx Debug Tasks

A TeamsFx project has pre-defined a set of VSCode tasks in its `.vscode/tasks.json`. These tasks are for local debug and have corresponding arguments as inputs. This page shows the details about how these tasks are defined and how to customize with your own args.

## Overall Contract

Aligning with the official VSCode schema, the `tasks.json` contains **`tasks`** top-level propertie, which defines all the tasks and execution sequence used by Teams Toolkit. Following shows the summary of those pre-defined tasks:

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;Label&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|-----|-----|
| **Start Teams App Locally** | The entry task of debug, to be referenced by `launch.json`. |
| **Validate & Install prerequisites** | Check and auto-resolve prerequisites required by local debug. |
| **Install NPM packages** | NPM install for each sub-project. |
| **Install Azure Functions binding extensions** | Install extension for Azure Functions sub-project. |
| **Start local tunnel** | Start local tunneling for bot sub-project. |
| **Setup Tab** | Prepare local launch information for Tab. |
| **Setup Bot** | Register resources and prepare local launch information for Bot. |
| **Setup SSO** | Register resources and prepare local launch information for SSO functionality. |
| **Build & Upload Teams manifest** | Build then upload Teams App manifest. |
| **Start services** | Launch all local services. |

> Note: Depend on your project type, your `tasks.json` may contain a subset of above tasks.
>
> For customization, all *debug-* tasks contain `args` as inputs. See each section of task definition about the `args` schema.

## Task Definition
This sections shows the details of each task.

### Start Teams App Locally

This task is the entry point of all other tasks. It represents the full flow to launch Teams app locally. If you'd like to skip any step(s), just comment it out, e.g.,

```json
{
    "label": "Start Teams App Locally",
    "dependsOn": [
        "Validate & Install prerequisites",
        //// comment out any step(s) you'd like to skip
        // "Install NPM packages",
        "Install Azure Functions binding extensions",
        "Start local tunnel",
        "Set up Tab",
        "Set up Bot",
        "Set up SSO",
        "Build & Upload Teams manifest",
        "Start services"
    ],
    "dependsOrder": "sequence"
}
```

### Validate & Install prerequisites

This task is to validate and install prerequisites that will be used in followed local debug steps. If you'd like to skip checking any prerequisite(s), just comment it out.

| Arguments       | type   | required | description                                                                                                                               |
|-----------------|--------|----------|------------------------------------------------------------------------------------------------------------|
| prerequisites   | array  | required | The enabled prerequisite checkers. Checkers: nodejs, m365Account, devCert, azureFunc, ngrok, dotnet, portOccupancy |
| portOccupancy   | array  | required | The ports to check if they are in use.                                                                    |

| prerequisites  | description |
|----------------|------------------------------------------------------------------------------------------------------------|
| nodejs | Validate if Node.js is installed. |
| m365Account | Sign-in prompt for Microsoft 365 account, then validate if the account enables the sideloading permission. |
| devCert | Install localhost SSL certificate. It's used to serve the development sites over HTTPS to debug the Tab app in Teams. |
| azureFunc | Install Azure Functions Core Tools. It's used to serve Azure Functions hosted project locally. |
| ngrok | Install Ngrok. Bot project requires a public message endpoint, and ngrok can help create public tunnel for your local service. |
| dotnet | Ensure .NET Core SDK is installed. TeamsFx Azure Functions project depends on extra .NET binding extensions for HTTP trigger authorization. |
| portOccupancy | Validate available ports to ensure those local debug ones are not occupied. |

#### Sample

```json
{
    "label": "Validate & Install prerequisites",
    "type": "teamsfx",
    "command": "debug-check-prerequisites",
    "args": {
        "prerequisites": [
            "nodejs",
            "m365Account",
            "func",
            //// comment out any checker(s) you'd like to skip
            // "ngrok",
            "portOccupancy"
        ],
        "portOccupancy": [
            53000, // tab service port
            3978, // bot service port
            //// add or update your own port(s) to be validated
            // 9239, // bot debug port
            2233
        ]
    }
},
```

For newly created project, there may be following ports to be validated:
- 53000: the default port for local tab service
- 3978: the default port for local bot service
- 9239: the default debugger port for local bot service
- 7071: the default port for local api/backend service
- 9229: the default debugger port for local api/backend service

### Install NPM packages

This task is to install npm packages for all sub projects.

| Arguments       | Type    | Required | Description                                                                                                   |
|-----------------|---------|----------|---------------------------------------------------------------------------------------------------------------|
| projects        | array   | required | The configuration for each subproject.                                                                        |
| forceUpdate     | boolean | optional | Default: false. *false*: only install when dependency changes. *true*: always run npm install script.|

| projects        | Type   | Required | Description                                                                                                     |
|-----------------|--------|----------|-----------------------------------------------------------------------------------------------------------------|
| npmInstallArgs  | array  | optional | The args of the `npm install` command. e.g. `["--no-audit"]` means execute the `npm install --no-audit` command.|
| cwd             | string | required | Target folder.                                                                                                  |

#### Sample
```json
{
    "label": "Install NPM packages",
    "type": "teamsfx",
    "command": "debug-npm-install",
    "args": {
        "projects": [
            {
                "cwd": "${workspaceFolder}/tabs",
                "npmInstallArgs": [
                    "--no-audit",
                    // use your own npm install args
                    "--registry=https://my-npm-reg/..."
                ],
            },
            {
                "cwd": "${workspaceFolder}/bot",
                "npmInstallArgs": ["--no-audit"],
            }
        ],
        "forceUpdate": false
    }
}
```

### Install Azure Functions binding extensions

This task is to install TeamsFx Azure Functions binding extensions for your backend API project. It's a VSCode built-in `shell` task so you can follow the [VSCode doc](https://code.visualstudio.com/docs/editor/tasks#_custom-tasks) to customize your own options.

#### Sample
```json
{
    "label": "Install Azure Functions binding extensions",
    "type": "shell",
    "command": "dotnet extensions.csproj -o ./bin --ignore-failed-sources",
    "options": {
        "cwd": "${workspaceFolder}/api",
        "env": {
            "PATH": "${command:fx-extension.get-dotnet-path}${env:PATH}"
        }
    },
    "presentation": {
        "reveal": "silent"
    }
}
```

> Note: the `${command:fx-extension.get-dotnet-path}` variable reference is to get dotnet path installed by Teams Toolkit (from the *Validate & Install prerequisites* task).

### Start local tunnel

This task is to start local tunnel service (ngrok) to make your local bot message endpoint public.

| Arguments       | Type    | Required | Description                                                                                                                                                                                             |
|-----------------|---------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| configFile      | string  | required | The ngrok config file path. Teams Toolkit will automatically generate one to `.fx/configs/ngrok.yml` and you can also use your own config. The config file schema can be found in [ngrok document](https://ngrok.com/docs/ngrok-agent/config#config-ngrok-tunnel-definitions). |
| useGlobalNgrok  | boolean | optional | Default: false. *false*: use the ngrok installed by Teams Toolkit. *true*: use global ngrok from PATH. |
| tunnelName      | string  | optional | Default: "bot". The name of ngrok tunnel to be started, need to align with the one defined in ngrok config file. The default value is "*bot*" which aligns with the one in `.fx/configs/ngrok.yml`. |
| reuse           | boolean | optional | Default: false. *false*: auto terminate this task when debug stops. *true*: keep the task executing when debug stops. |

#### Sample
```json
{
    "label": "Start local tunnel",
    "type": "teamsfx",
    "command": "debug-start-local-tunnel",
    "args": {
        "configFile": ".fx/configs/ngrok.yml",
        "useGlobalNgrok": false,
        // "tunnelName": "bot" // the tunnel name defined in ngrok.yml
        // "reuse": false // false: auto-terminate when debug stops | true: keep executing when debug stops
    },
    "isBackground": true,
    "problemMatcher": "$teamsfx-local-tunnel-watch",
},
```

### Set up Tab

This task is to prepare local launch information for Tab.

| Arguments | Type | Required | Description |
|--|--|--|--|
| tabBaseUrl | string | required | The base url that the Tab app will be hosted on. |

#### Sample
```json
{
    "label": "Set up Tab",
    "type": "teamsfx",
    "command": "debug-set-up-tab",
    "args": {
        "baseUrl": "https://localhost:53000",
        //// or use your own local port
        // "baseUrl": "https://localhost:23000",
    }
}
```

### Set up Bot

This task is to register resources and prepare local launch information for Bot.

| Arguments | Type | Required | Description |
|--|--|--|--|
| botId                | string | optional | The AAD app client id for bot. Set this config to use an existing bot. |
| botPassword          | string | optional | The AAD app client secret for bot. Set this config to use an existing bot. |
| botMessagingEndpoint | string | required | The bot messaging endpoint. |

#### Sample
```json
{
    "label": "Set up Bot",
    "type": "teamsfx",
    "command": "debug-set-up-bot",
    "args": {
        //// Use your own AAD App for bot
        // "botId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        //// Your own AAD secret as plain text
        // "botPassword": "your-client-secret",
        //// or from environment variable
        // "botPassword": "${env:YOUR_CLIENT_SECRET}",
        "botMessagingEndpoint": "api/messages",
    }
}
```

### Set up SSO

This task is to register resources and prepare local launch information for SSO functionality.

| Arguments | Type | Required | Description |
|--|--|--|--|
| clientId            | string | optional | The AAD app client id for SSO. Set this config to use an existing AAD App. |
| clientSecret        | string | optional | The AAD app client secret for SSO. Set this config to use an existing AAD App. |
| objectId            | string | optional | The AAD app object id for SSO. Set this config to use an existing AAD App. |
| accessAsUserScopeId | string | optional | The AAD app access_as_user scope id for SSO. Set this config to use an existing AAD App. |

#### Sample
```json
{
    "label": "Set up SSO",
    "type": "teamsfx",
    "command": "debug-set-up-sso",
    "args": {
        //// Use your own AAD App for SSO
        // "clientId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        // "clientSecret": "plain-text or ${env:YOUR_CLIENT_SECRET}",
        // "objectId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        // "accessAsUserScopeId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    }
}
```

### Build & Upload Teams manifest

This task is to build then upload Teams App manifest. If you specfic your own app package path, it skips building package but directly upload your own package.

| Argument | Type | Required | Description |
|--|--|--|--|
| `appPackagePath` | string | optional | Teams manifest app package path. If undefined, TeamsFx will build and upload the manifest according to the template in `templates/appPackage/manifest.template.json`. If the value is a `.zip` file, TeamsFx will upload the manifest without building. |

#### Sample
```json
{
    "label": "Build & Upload Teams manifest",
    "type": "teamsfx",
    "command": "debug-prepare-manifest",
    "args": {
        //// Use your own app package
        // "appPackagePath": "somepath.zip"
    },
}
```

### Start services
#### Sample
```json
{
    "label": "Start services",
    "dependsOn": [
        "Start frontend",
        "Start backend",
        "Start bot"
    ]
},
{
    "label": "Start frontend",
    "type": "shell",
    "command": "npm run dev:teamsfx",
    "isBackground": true,
    "options": {
        "cwd": "${workspaceFolder}/tabs"
    },
    "problemMatcher": {
        "pattern": {
            "regexp": "^.*$",
            "file": 0,
            "location": 1,
            "message": 2
        },
        "background": {
            "activeOnStart": true,
            "beginsPattern": ".*",
            "endsPattern": "Compiled|Failed"
        }
    }
},
{
    "label": "Start backend",
    "type": "shell",
    "command": "npm run dev:teamsfx",
    "isBackground": true,
    "options": {
        "cwd": "${workspaceFolder}/api",
        "env": {
            "PATH": "${command:fx-extension.get-func-path}${env:PATH}"
        }
    },
    "problemMatcher": {
        "pattern": {
            "regexp": "^.*$",
            "file": 0,
            "location": 1,
            "message": 2
        },
        "background": {
            "activeOnStart": true,
            "beginsPattern": "^.*(Job host stopped|signaling restart).*$",
            "endsPattern": "^.*(Worker process started and initialized|Host lock lease acquired by instance ID).*$"
        }
    },
    "presentation": {
        "reveal": "silent"
    }
},
{
    "label": "Start bot",
    "type": "shell",
    "command": "npm run dev:teamsfx",
    "isBackground": true,
    "options": {
        "cwd": "${workspaceFolder}/bot"
    },
    "problemMatcher": {
        "pattern": {
            "regexp": "^.*$",
            "file": 0,
            "location": 1,
            "message": 2
        },
        "background": {
            "activeOnStart": true,
            "beginsPattern": "[nodemon] starting",
            "endsPattern": "restify listening to|Bot/ME service listening at|[nodemon] app crashed"
        }
    },
    "presentation": {
        "reveal": "silent"
    }
}
```

## Frequently Asked Questions
### How to customize the service ports?
For frontend:
1. Change the `ports` in the `Validate & Install prerequisites` task.
1. Set the `PORT` environment variable in `tabs/.env.teamsfx.local`.
2. Set the `tabBaseUrl` config in `.vscode/tasks.json`.

For bot:
1. Change the `ports` in the `Validate & Install prerequisites` task.
1. Update the bot tunnel in the ngrok config file `.fx/configs/ngrok.yml`.
1. Set the port value in bot service code or set the port environment variable in `bot/.env.teamsfx.local`.

For backend:
1. Change the `ports` in the `Validate & Install prerequisites` task.
1. Set the port value in the start script in api/package.json.
2. If SSO is enabled, set the `REACT_APP_FUNC_ENDPOINT` environment variable in `tabs/.env.teamsfx.local`, set the `API_ENDPOINT` environment variable in `api/.env.teamsfx.local`.
3. If SSO is enabled and bot is included, set set the `API_ENDPOINT` environment variable in `bot/.env.teamsfx.local`.

### How to use the existing AAD app for SSO?
Method 1:
1. Set the `aadObjectId`, `aadClientId`, `aadClientSecret` config in `.vscode/tasks.json`.

Method 2:
1. Set the `aadObjectId`, `aadClientId` config in `.vscode/tasks.json`.
2. If bot is included, set the `M365_CLIENT_SECRET` environment variable in `bot/.env.teamsfx.local`.
3. If backend is included, set the `M365_CLIENT_SECRET` environment variable in `api/.env.teamsfx.local`.

### How to use the existing bot?
Method 1:
1. Set the `botId`, `botPassword` config in `.vscode/tasks.json`.

Method 2:
1. Set the `botId` config in `.vscode/tasks.json`.
2. set the `BOT_PASSWORD` environment variable in `bot/.env.teamsfx.local`.

### How to use my own bot messaging endpoint?
1. Remove `Start local tunnel` dependency from `Start Teams App Locally` task.
2. Set the `botMessagingEndpoint` config in `.vscode/tasks.json`.

### How to install the packages for an existing app which the package manager is not npm?
If the package manager is yarn, PNPM or other tools, user can use a self-defined task instead.
#### Sample
```
{
    "label": "install packages",
    "type": "shell",
    "command": "yarn"
    "options": {
        "cwd": "${workspaceFolder}"
    }
}
```

