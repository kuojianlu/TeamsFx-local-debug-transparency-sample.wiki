# TeamsFx Debug Tasks

A TeamsFx project has pre-defined a set of VSCode tasks in its `.vscode/tasks.json`. These tasks call TeamsFx-specific commands with corresponding arguments. This page shows the details about how these tasks are defined and how to customize with your own args.

## Overall Contract

Aligning with the official VSCode schema, the `tasks.json` contains **`tasks`** and **`inputs`** top-level properties. The **`tasks`** define all the tasks and execution sequence used by Teams Toolkit, while the **`inputs`** define the required args when calling Teams Toolkit commands. Following shows the summary of those pre-defined tasks:

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;Label&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|-----|-----|
| **Start Teams App Locally** | The entry task of debug, to be referenced by `launch.json`. |
| **Validate & Install prerequisites** | Check and auto-resolve prerequisites required by local debug. |
| **Install NPM packages** | NPM install for each sub-project. |
| **Install Azure Functions binding extensions** | Install extension for Azure Functions sub-project. |
| **Start local tunnel** | Start local tunneling for bot sub-project. |
| **Prepare Teams App dependencies** | Register resources for Teams App and prepare local launch information. |
| **Build & Upload Teams manifest** | Build then upload Teams App manifest. |
| **Start services** | Launch all local services. |

> Note: Depend on your project type, your `tasks.json` may contain a subset of above tasks.
>
> For customization, some tasks directly contain `args` and some tasks have `args` in their inputs. All the `args` can be editted. See each section of task definition about the `args` schema.

### TeamsFx Variable Reference
Like [VS Code variable reference](https://code.visualstudio.com/docs/editor/variables-reference), TeamsFx has pre-defined some variables to be referenced in the **`inputs`** section.
| Variable | Description
|--|--
| `${teamsfx:workspaceFolder}` | The path of the folder opened in VS Code.
| `${teamsfx:botTunnelEndpoint}` | The tunnel endpoint for bot that is created in **Start local tunnel** task.
| `${teamsfx:ngrokBinFolder}` | The ngrok bin folder installed by TeamsFx. If teamsfx cannot find ngrok, it will automatically download ngrok and return the ngrok bin folder.
| `${auto}` | A placeholder. TeamsFx will automatically resolve its value.

## Task Definition
This sections shows the details of each task.

### Start Teams App Locally

```json
{
    "label": "Start Teams App Locally",
    "dependsOn": [
        "Validate & Install prerequisites",
        "Install NPM packages",
        "Install Azure Functions binding extensions",
        "Start local tunnel",
        "Prepare Teams App dependencies",
        "Build & Upload Teams manifest",
        "Start services"
    ],
    "dependsOrder": "sequence"
}
```

### Validate & Install prerequisites

#### Sample

```json
"tasks": [
    {
        "label": "Validate & Install prerequisites",
        "type": "shell",
        "command": "exit ${input:validate-and-install-prerequisites}"
    }
],
"inputs": [
{
        "id": "validate-and-install-prerequisites",
        "type": "command",
        "command": "fx-extension.check-prerequisites",
        "args": {
            "prerequisites": [
               "nodejs",
               "m365Account",
               "devCert",
               "func",
               "ngrok",
               "ports"
            ],
            "ports": [53000, 3978, 9239]
        }
    }
]
```

#### Arguments
| Arguments       | type   | required | description                                                                                                                               |
|-----------------|--------|----------|------------------------------------------------------------------------------------------------------------|
| prerequisites   | array  | required | The enabled prerequisite checkers. Checkers: nodejs, m365Account, devCert, azureFunc, dotnet, ngrok, ports |
| ports           | array  | required | The ports to check if they are in use.                                                                     |

### Install NPM packages

#### Sample
```json
"tasks": [
    {
        "label": "Install NPM packages",
        "type": "shell",
        "command": "exit ${input:install-npm-packages}"
    }
],
"inputs": [
    {
        "id": "install-npm-packages",
        "type": "command",
        "command": "fx-extension.npm-install",
        "args": {
            "projects": [
                {
                    "npmInstallArgs": ["--no-audit"],
                    "cwd": "${teamsfx:workspaceFolder}/tabs"
                },
                {
                    "npmInstallArgs": ["--no-audit"],
                    "cwd": "${teamsfx:workspaceFolder}/bot"
                }
            ],
            "forceUpdate": false
        }
    }
```

#### Arguments
| Arguments       | Type    | Required | Description                                                                                                   |
|-----------------|---------|----------|---------------------------------------------------------------------------------------------------------------|
| projects        | array   | required | The configuration for each subproject.                                                                        |
| forceUpdate     | boolean | optional | Default: false. The `fx-extension.npm-install` command will skip to install the dependencies if they are not changed. If force update equals to `true`, the npm install command will always be executed. |

##### Project Configuration
| Arguments       | Type   | Required | Description                                                                                                     |
|-----------------|--------|----------|-----------------------------------------------------------------------------------------------------------------|
| npmInstallArgs  | array  | optional | The args of the `npm install` command. e.g. `["--no-audit"]` means execute the `npm install --no-audit` command.|
| cwd             | string | required | Target folder.                                                                                                  |


### Install Azure Functions binding extensions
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
#### Arguments
User can modify `env.path` to a custom dotnet path.

### Start local tunnel
#### Sample
```json
{
    "label": "Start local tunnel",
    "type": "teamsfx",
    "command": "start-local-tunnel",
    "args": {
        "configFile": "${teamsfx:workspaceFolder}/.fx/configs/ngrok.yml",
        "binFolder": "${teamsfx:ngrokBinFolder}",
        "reuse": false
    },
    "isBackground": true,
    "problemMatcher": "$teamsfx-local-tunnel-watch",
    "presentation": {
        "reveal": "silent"
     }
}
```

#### Arguments

| Arguments       | Type    | Required | Description                                                                                                                                                                                             |
|-----------------|---------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| configFile      | string  | required | The ngrok config file path. It should include the bot tunnel config. The config file schema can be found in [this document](https://ngrok.com/docs/ngrok-agent/config#config-ngrok-tunnel-definitions ) |
| binFolder       | string  | required | The ngrok bin folder.                                                                                                                                                                                   |
| reuse           | boolean | optional | Default: false. The value `false` means to auto terminate this task when debug stops. The value `true` means to keep the task executing when debug stops.                                               |



### Prepare Teams App dependencies

#### Sample
```json
"tasks": [
    {
        "label": "Prepare Teams App dependencies",
        "type": "shell",
        "command": "exit ${input:prepare-teams-app-dependencies}",
        "presentation": {
            "reveal": "never"
        }
    }
],
"inputs": [
    {
        "id": "prepare-teams-app-dependencies",
        "type": "command",
        "command": "fx-extension.prepare-app-dependencies",
        "args": {
            "enabledSteps": [
                "registerBot",
                "registerSSOAAD",
                "generateEnv"
            ],
            "appConfigs": {
                "tabBaseUrl": "https://localhost:53000",
                "aadObjectId": "${auto}",
                "aadClientId": "${auto}",
                "aadClientSecret": "${auto}",
                "botId": "${auto}",
                "botPassword": "${auto}",
                "botMessagingEndpoint": "${teamsfx:botTunnelEndpoint}/api/messages"
            }
        }
    }
]
```

#### Arguments
| Argument | Type | Required | Description
|--|--|--|--
| `enabledSteps` | array of string | required | The running steps. The values are pre-defined by TeamsFx. <br/> `registerBot`: register a Bot. <br/> `registerSSOAAD`: register an AAD app for SSO. <br/> `generateEnv`: generate the environment variables for local services.
| `appConfigs` | object | required | The configurations.

##### appConfigs
| Argument | Type | Required | Description
|--|--|--|--
| `tabBaseUrl` | string | required | The base url that the Tab app will be hosted on.
| `aadObjectId` | string | optional | The object id of the AAD app for SSO. Set this config to use an existing AAD app. If the value is `${auto}`, TeamsFx will register an AAD app.
| `aadClientId` | string | optional | The client id of the AAD app for SSO. Set this config to use an existing AAD app. If the value is `${auto}`, TeamsFx will register an AAD app.
| `aadClientSecret` | string | optional | The client secret of the AAD app for SSO. Set this config to use an existing AAD app. If the value is `${auto}`, TeamsFx will register an AAD app.
| `botId` | string | optional | The bot id. Set this config to use an existing bot. If the value is `${auto}`, TeamsFx will register a bot.
| `botPassword` | string | optional | The bot password. Set this config to use an existing bot. If the value is `${auto}`, TeamsFx will register a bot.
| `botMessagingEndpoint` | string | required | The bot messaging endpoint.

### Build & Upload Teams manifest

#### Sample
```json
"tasks": [
    {
        "label": "Build & Upload teams manifest",
        "type": "shell",
        "command": "exit ${input:build-and-upload-teams-manifest}",
        "presentation": {
            "reveal": "never"
        }
    },
],
"inputs": [
    {
        "id": "build-and-upload-teams-manifest",
        "type": "command",
        "command": "fx-extension.prepare-manifest",
        "args": {
            "manifestPackagePath": "${auto}"
        }
    }
]
```

#### Arguments
| Argument | Type | Required | Description
|--|--|--|--
| `manifestPackagePath` | string | required | Teams manifest app package path. <br/> If the value is `${auto}`, TeamsFx will build and upload the manifest according to the template in `templates/appPackage/manifest.template.json`. <br/> If the value is a folder, TeamsFx will build and upload the specified manifest. <br/> If the value is a `.zip` file, TeamsFx will upload the manifest without building.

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
1. Update the bot tunnel in the ngrok config file `.fx/config/ngrok.yml`.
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

