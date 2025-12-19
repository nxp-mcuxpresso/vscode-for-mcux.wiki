# MCUXpresso Task Definition

An MCUXpresso task, or a list of tasks, must respect a JSON schema defined by the MCUXpresso for VS Code extension. Files that respect the following pattern `mcuxpresso-tasks*.json` are automatically validated against the schema, when opened and edited within VS Code. Also, all tasks added in `tasks.json` that are MCUXpresso-specific (i.e. `"type": "MCUXpresso"`) are also validated against the same schema.

There are multiple actions that can be performed using the MCUXpresso task system, and each of the actions requires a specific set of command options to be defined. The command options are defined within the `commandOptions` property of the task object.

## MCUXpresso Task

Each task needs at least the `"type"`, `"version"`, `"label"`, and `"commandOptions"` properties. The `"runOptions"` property is optional but it allows controlling the execution details of the task.

The sections below list the available commands and their required options.

### High-level view of the basic properties

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| type | "MCUXpresso" | ✓ |  | MCUXpresso task type. |
| version | string | ✓ |  | MCUXpresso task version. |
| label | string | ✓ |  | The task label. This will be displayed in the Terminal view inside VS Code. |
| description | string |  |  | Optional description of the MCUXpresso task's purpose and functionality. |
| id | string |  |  | Optional ID that can be assigned and help to uniquely identify the task within a sequence of tasks. |
| runOptions | object |  |  | Options that help controlling various aspects of the task execution. |
| &nbsp;&nbsp;&nbsp;&nbsp;awaitPreviousTasksCompletion | boolean |  |  | Whether to wait for all the previous async tasks to complete before starting current task. By default, previous tasks are not awaited for completion. |
| &nbsp;&nbsp;&nbsp;&nbsp;awaitTaskCompletion | boolean |  |  | Whether to wait for the task to complete before starting the next task. By default, task is awaited for completion. |
| &nbsp;&nbsp;&nbsp;&nbsp;executionDelay | number |  |  | Delay execution of current task with the given number of seconds. By default, no delay is applied. |
| &nbsp;&nbsp;&nbsp;&nbsp;executionTimeout | number |  |  | Timeout (in seconds) for current task execution. Task will be terminated once timeout occurs. A non-negative and non-zero value is valid. By default, no timeout is used. |
| &nbsp;&nbsp;&nbsp;&nbsp;retryCount | number |  |  | If task fails, retry for the specified number of times. Retrying might help in certain setups, for example when retrieving data over an unreliable network connection. By default, no retries are performed. |
| &nbsp;&nbsp;&nbsp;&nbsp;skip | boolean |  |  | Whether to skip the task. By default, task is executed. |
| &nbsp;&nbsp;&nbsp;&nbsp;taskOutputFile | string |  |  | Path to a file that will contain the task's output. By default, a temporary file is automatically created. |
| commandOptions | object (combined) | ✓ |  | See specific command details below |

### Available commands

The `commandOptions` property defines the specific command to execute and its parameters.

#### Base Command Property

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| command | "installDependencies" &#124; "installRemoteRepo" &#124; "installRemoteStandalonePackage" &#124; "installLocalRepo" &#124; "installLocalArchive" &#124; "installAchProduct" &#124; "uninstallRepo" &#124; "importExampleFromRepo" &#124; "importProject" &#124; "removeProject" &#124; "buildProject" &#124; "cleanProject" &#124; "rebuildProject" &#124; "eraseFlash" &#124; "programFlash" &#124; "runDebugProject" | ✓ |  | The MCUXpresso command to execute. |


### Description of individual commands

The section below provides details about each of the command type supported by the MCUXpresso for VS Code extension.

#### Command: `"installDependencies"`

Properties supported by the "installDependencies" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "installDependencies" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;dependencyType | "sdkDeveloper" &#124; "zephyrDeveloper" &#124; "matterDeveloper" &#124; "debugSupport" | ✓ |  | Types of dependencies valid for "installDependencies" task. |

#### Command: `"installRemoteRepo"`

Properties supported by the "installRemoteRepo" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "installRemoteRepo" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;repoDestinationPath | string | ✓ |  | Destination path used by "installRemoteRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoManifestFile | string |  |  | Manifest file used by "installRemoteRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoRevision | string | ✓ |  | Repository revision used by "installRemoteRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoType | "mcuxsdk_2.x" &#124; "mcuxsdk" &#124; "mcuxsdk_int" &#124; "zephyr" &#124; "zephyr_nxp" &#124; "matter" &#124; "matter_nxp" | ✓ |  | Repository type used by "installRemoteRepo" task. |

#### Command: `"installRemoteStandalonePackage"`

Properties supported by the "installRemoteStandalonePackage" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "installRemoteStandalonePackage" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;packageDestinationPath | string | ✓ |  | Installation package path used by "installRemoteStandalonePackage" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;packageJsonFile | string | ✓ |  | JSON file name associated to the desired package used by "installRemoteStandalonePackage" task. See https://mcuxpresso.nxp.com/vscode/NXP.json for all the available packages. |
| &nbsp;&nbsp;&nbsp;&nbsp;packageVersion | string | ✓ |  | Version of the package installed via "installRemoteStandalonePackage" task. |

#### Command: `"installLocalRepo"`

Properties supported by the "installLocalRepo" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "installLocalRepo" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;repoPath | string | ✓ |  | Path to the local repository used by "installLocalRepo" task. |

#### Command: `"installLocalArchive"`

Properties supported by the "installLocalArchive" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;archiveDestinationPath | string | ✓ |  | Archive installation path used by "installLocalArchive" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;archivePath | string | ✓ |  | Archive path used by "installLocalArchive" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "installLocalArchive" |  |  |  |

#### Command: `"uninstallRepo"`

Properties supported by the "uninstallRepo" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "uninstallRepo" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;deleteFromDisk | boolean |  |  | Whether to delete repository from disk once task is executed. By default, repo is not deleted from disk. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoPath | string | ✓ |  | Path to the repository to uninstall. |

#### Command: `"importExampleFromRepo"`

Properties supported by the "importExampleFromRepo" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;appType | "inRepository" &#124; "inWorkspace" &#124; "freestanding" | ✓ |  | Application type to be created by the "importExampleFromRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;boardID | string | ✓ |  | Board ID used by the "importExampleFromRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "importExampleFromRepo" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;exampleLocation | string | ✓ |  | Folder name for a workspace application or a full path for freestanding application. Used by the "importExampleFromRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;importedProjectName | string | ✓ |  | Project name of the example imported using the "importExampleFromRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;outOfTreeBoardsDir | string |  |  | Custom board folder used by "importExampleFromRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoPath | string | ✓ |  | Path to the repository containing the example. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoTemplateID | string | ✓ |  | ID of the template example imported using the "importExampleFromRepo" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;toolchainPath | string | ✓ |  | Toolchain or Zephyr SDK path used by the "importExampleFromRepo" task. |

#### Command: `"importProject"`

Properties supported by the "importProject" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "importProject" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;projectDestinationPath | string | ✓ |  | Project destination path used by "importProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;projectPath | string | ✓ |  | Project path used by "importProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;repoPath | string |  |  | Repository path used by "importProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;toolchainPath | string |  |  | Toolchain or Zephyr SDK path used by "importProject" task. |

#### Command: `"removeProject"`

Properties supported by the "removeProject" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "removeProject" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;deleteFromDisk | boolean |  |  | Whether to delete project from disk once task is executed. By default, project is not deleted. |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "removeProject" task. |

#### Command: `"buildProject"`

Properties supported by the "buildProject" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;buildConfigName | string | ✓ |  | Build configuration used by "buildProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;buildConfigOverride | object |  |  | Override settings used by "buildProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boardID | string |  |  | Board ID. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;buildDir | string |  |  | Build directory. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cmakeExtraArgs | string |  |  | Extra CMake arguments to be passed at build time. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;debugConsole | "default" &#124; "semihost" &#124; "uart" &#124; "none" |  |  | Debug console type used by the application. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "buildProject" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "buildProject" task. |

#### Command: `"cleanProject"`

Properties supported by the "cleanProject" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;buildConfigName | string | ✓ |  | Build configuration used by "cleanProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;buildConfigOverride | object |  |  | Override settings used by "cleanProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boardID | string |  |  | Board ID. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;buildDir | string |  |  | Build directory. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cmakeExtraArgs | string |  |  | Extra CMake arguments to be passed at clean time. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;debugConsole | "default" &#124; "semihost" &#124; "uart" &#124; "none" |  |  | Debug console type used by the application. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "cleanProject" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "cleanProject" task. |

#### Command: `"rebuildProject"`

Properties supported by the "rebuildProject" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;buildConfigName | string | ✓ |  | Build configuration used by "rebuildProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;buildConfigOverride | object |  |  | Override settings used by "rebuildProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boardID | string |  |  | Board ID. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;buildDir | string |  |  | Build directory. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cmakeExtraArgs | string |  |  | Extra CMake arguments to be passed at rebuild time. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;debugConsole | "default" &#124; "semihost" &#124; "uart" &#124; "none" |  |  | Debug console type used by the application. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "rebuildProject" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "rebuildProject" task. |

#### Command: `"eraseFlash"`

Properties supported by the "eraseFlash" command.

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "eraseFlash" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;debugConfigName | string |  |  | Debug configuration name to be used by the "eraseFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;debugConfigOverride | object |  |  | Override settings from debug configuration, used by the "eraseFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;probeSN | string | ✓ |  | Probe serial number to be used by the "eraseFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "eraseFlash" task. |

#### Command: `"programFlash"`

Properties supported by the "programFlash" command.

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;baseAddressHex | string |  |  | Base address (hex format) for the file that will be programmed by the "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "programFlash" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;debugConfigName | string |  |  | Debug configuration name to be used by the "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;debugConfigOverride | object |  |  | Override settings from debug configuration, used by the "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;eraseAllFlash | boolean |  |  | Whether to erase all flash during execution of "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;fileToProgram | string |  |  | Path to the binary/executable file to be programmed by the "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;probeSN | string | ✓ |  | Probe serial number to be used by the "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "programFlash" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;resetTargetOnExecution | boolean |  |  | Whether to reset target after the completion of the "programFlash" task. |

#### Command: `"runDebugProject"`

Properties supported by the "runDebugProject" command:

| Property | Type | Required | Constraints | Description |
| -------- | ---- | -------- | ----------- | ----------- |
| &nbsp;&nbsp;&nbsp;&nbsp;appOutputFile | string |  |  | Application output file path to be used by the "runDebugProject" task. By default, a temporary file is created. |
| &nbsp;&nbsp;&nbsp;&nbsp;command | "runDebugProject" |  |  |  |
| &nbsp;&nbsp;&nbsp;&nbsp;debugConfigName | string |  |  | Debug configuration name to be used by the "runDebugProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;debugConfigOverride | object |  |  | Override settings from debug configuration, used by the "runDebugProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;probeSN | string | ✓ |  | Probe serial number to be used by the "runDebugProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;projectName | string | ✓ |  | Project name used by "runDebugProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;terminatePattern | string |  |  | Terminate pattern used by the "runDebugProject" task. |
| &nbsp;&nbsp;&nbsp;&nbsp;terminateTimeout | number |  |  | Terminate timeout used by the "runDebugProject" task. By default, 60 seconds is the default timeout. |
