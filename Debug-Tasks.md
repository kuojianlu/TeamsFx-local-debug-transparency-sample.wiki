# TeamsFx Debug Tasks

A TeamsFx project has pre-defined a set of VSCode tasks in its `.vscode/tasks.json`. These tasks call TeamsFx-specific commands with corresponding arguments. This page shows the details about how these tasks are defined and how to customize with your own args.

## Overall Contract

Aligning with the official VSCode schema, the `tasks.json` contains **tasks** and **inputs** top-level properties. The **tasks** define all the tasks and execution sequence used by Teams Toolkit, while the **inputs** define the required args when calling Teams Toolkit commands. Following shows the summary of those pre-defined tasks:

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;Label&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description | Where to customize |
|-----|-----|-----|
| **Start Teams App Locally** | The entry task of debug, to be referenced by `launch.json`. | Edit `dependsOn`. |
| **Validate & Install prerequisites** | Check and auto-resolve prerequisites required by local debug. | Edit `args` in its input. |
| **Install NPM packages** | NPM install for each sub-project. | Edit `args` in its input. |
| **Install Azure Functions binding extensions** | Install extension for Azure Functions sub-project. | Edit `command` and `options`. |
| **Start local tunnel** | Start local tunneling for bot sub-project. | Edit `args`. |
| **Prepare Teams App dependencies** | Register resources for Teams App and prepare local launch information. | Edit `args` in its input. |
| **Build & Upload Teams manifest** | Build then upload Teams App manifest. | Edit `args` in its input. |
| **Start services** | Launch all local services. | Edit its dependent tasks. |

> Note: Depend on your project type, your `tasks.json` may contain a subset of above tasks.

### TeamsFx Variable Reference

## Task Definition
This sections shows the details of each task.

### Start Teams App Locally

### Validate & Install prerequisites

### Install NPM packages

### Install Azure Functions binding extensions

### Start local tunnel

### Prepare Teams App dependencies

### Build & Upload Teams manifest

### Start services

## Frequently Asked Questions
