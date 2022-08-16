# TeamsFx Debug Tasks

A TeamsFx project has pre-defined a set of VSCode tasks in its `.vscode/tasks.json`. These tasks call TeamsFx-specific commands with corresponding arguments. This page shows the details about how these tasks are defined and how to customize with your own args.

## Overall Contract

Aligning with the official VSCode schema, the `tasks.json` contains **tasks** and **inputs** top-level properties. The **tasks** define all the tasks and execution sequence used by Teams Toolkit, while the **inputs** define the required args when calling Teams Toolkit commands. Following shows the summary of those pre-defined tasks:

|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;Label&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Description|Where to customize|
|-----|-----|-----|
|**Start Teams App Locally**|The entry task of debug, to be referenced by `launch.json`.|Adjust its `dependsOn` array.|
|**Validate & Install prerequisites**|Check and auto-resolve prerequisites required by local debug.|Edit `args` object in its input.|
||||

> Note: Depend on your project type, your `tasks.json` may contain a subset of above tasks.

### TeamsFx Variable Reference

## Task Definition
This sections shows the details of each task.

### Start Teams App Locally

### Validate & Install prerequisites

###

## Frequently Asked Questions