PROJECTS view provides a suite of possibilities for creating or importing an application. Also, this view is responsible to manage the created projects in order to add/remove components, build, debug, remove existing ones.

## Import a project from source repository

Once a [source repository](Import-Repository) is available in MCUXpresso for VS Code, you can create your own application by importing an example from the repository.

You have several options to open the wizard to create a project:
1. Select the desired available repository within IMPORTED REPOSITORIES view, right-click on it and select "Import Example Application from an Installed Repository" or
2. From PROJECTS view (in case it has no projects yet) press "Import Example from Repository" button or
3. From PROJECTS view toolbar select "Import Example Application from an Imported Repository" option.

![Import Example](./pictures/nxp-import-example-application.png)

Selecting one of the above options will open a wizard with few steps to follow until the project can be generated.

![Import Example Wizard](./animation/nxp-create-project.gif)

You then have to fulfill some required fields:
- **Choose a repository** - select from the imported source repository (can be MCUXpresso, Zephyr or a custom one)
- **Choose a board** - select one listed here (the ones available within the selected repository)
- **Choose a template** - this is the list of available project templates for selected repository/board from above
- **App type** - choose "Repository application" if you want to use the application directly in the repository folder (example's sources will not be copied), "Freestanding application" if you want to keep the application in the MCUXpresso's workspace (example's sources will be copied) or "Workspace application" if you want to generate the project in the repository workspace (see [Zephyr Application Development](https://docs.zephyrproject.org/latest/develop/application/index.html) for details). If this field is not available, it means there is only a single option and this is chosen by default. At the time of writing this document, for MCUXpresso SDK older than 24.12 only "Freestanding" options is available, while for Matter only "Repository application" can be used. The rest of repositories have several options as described in each "Working with \<repository\>" documentation page. 
- **Name** - project name. This will be further referred in the workspace. If the project's name already exists, an error will indicate this
- **Location** - path for the project. The path will be created if not exists. This field is available, unless the application is kept in repository. 
- **Choose a toolchain** - select one of the already installed toolchains
- **Open readme file after project is imported** - this option will open existing example readme in case it exists (when the project will be created, after pressing "Import" button); this option is unchecked by default


## Import an existing project

Import an existing MCUXpresso project by selecting one of the following options:
1. From PROJECTS view (in case it has no projects yet) press "Import MCUXpresso for VS Code Project" button or
2. From PROJECTS view toolbar select "Import MCUXpresso for VS Code Project" option.

![Import Project](./pictures/nxp-import-project.png)

From the wizard, select the existing project (choose from archived, folder project options or executable; choosing an executable file will result in creating a new project that will allow debugging and accessing the available binary tools options for that executable).

![Import Project Wizard](./pictures/nxp-import-project-wizard.png)

You have to fill the required fields:
- **Import path** - select the project archive path
- **Destination** - select the path where the project will be imported
- **Choose a repository** - select one of the already imported repositories which are compatible with the imported project type. Pick a suitable one or use *Add repository path* option from the combobox
- **Choose a toolchain** - select one of the already installed toolchains. Pick a suitable one or use *Add toolchain path* option from the combobox

## Import a project based on an existing executable file 

To import a project from an existing executable press the "Executable" button from the import project wizard, choose the executable file and fill in the required information ( destination, toolchain).

![Import Executable Project](./pictures/nxp-import-executable-project.png)

Since the newly created project won't contain any source files this project won't have the option to build/rebuild the project or to create any build configuration.
However, the project can be debugged once a device target is associated with the project. This can be done by either associating a repository with the project or by simply starting a debug session and providing the necessary information.

For example, on LinkServer the extension will first present a list of all the supported devices.

![LinkServer devices](./pictures/nxp-linkserver-devices.png)

A project resulted from importing an executable file has the existing binary tools support: Image Info options and the tools from "Binary utilities" menu are available.

## Import an existing project from folder

To import an existing project from folder choose "Folder" button from the import project wizard.

![Import Project from Folder](./pictures/nxp-import-project-folder.png)

If the selected folder is an actual project, the path will be automatically filled in "Import Path" field.

Otherwise, a quick pick will appear listing the available projects in the given folder plus its nested directories, recursively. User can choose only one project from the list, and the "Import Path" field will be filled accordingly.

![Import Project Quick Pick](./pictures/nxp-import-quick-pick.png)

> **Note:** Importing projects from installed repositories is not available using "Import Project from Folder". To import an SDK project, please use the "Import Example from Repository" option. 

## Export a project

An existing project can be exported to an archive. This can be achieved by selecting a project, open context menu and select Project -> Export MCUXpresso Project Archive.

![Export Project Archive](./pictures/nxp-export-project.png)

You'll be asked then to provide a path where the archive will be generated. The default is the path where the project is located.

## Move a project from one machine to another

A project can be moved from one machine to another by using the export and import project features.

First you need to export the desired project using [Export MCUXpresso Project Archive](#export-a-project) option. After that, you need to copy the generated project archive to the other machine.

Once the project archive is available on the second machine, you can use the [Import Project Wizard](#import-an-existing-project) feature to import the project.

After importing the project, the repository and toolchain paths are updated according to the values selected in the Import Project Wizard. 

The extension reports all paths in project settings files (files in `.vscode` project directory) that could not be automatically resolved. In this case, the user needs to manually update them.

![Invalid Paths](./pictures/nxp-import-project-invalid-paths.png)

## Build configuration

The PROJECTS view displays all available build configurations for each project. One is selected by default, any other can be selected using "Set as Default" option.

![Build configurations](./pictures/nxp-build-configurations.png)

Additionally, you can add, duplicate, edit or delete a build configuration.

![Build configurations options](./pictures/nxp-build-configuration-operations.png)

## Build project

The next step is to build the executable file. Use **Build Selected** option from toolbar or right click on the desired project and select **Build selected**. This will start building the selected build configuration. The output generated files can be found in the VS Code Explorer view.

![Build option](./pictures/nxp-build.png)

## Debug configurations

The PROJECTS view allows you to manage debug configurations for your projects. You can add, remove, duplicate, and edit debug launch configurations. Moreover, using the inline buttons associated to each debug configuration, you can easily start a debug session using the selected configuration.

There is also a **Default** debug configuration that you can manually set. The default debug configuration will be used when you start a debug session by clicking the **Debug** button associated to the project.

![Debug configurations](./pictures/nxp-debug-configurations.png)

When there is no **Default** debug configuration and the **Debug** button associated to a project is clicked, the extension will prompt you to select a debug configuration from a list of available configurations, if this is the case. The debug configuration selected using the quick-pick will be set as the default debug configuration for the project.

![Debug configuration selection](./pictures/nxp-debug-configuration-selection.png)

Debug configuration editing is achieved by using the built-in VS Code editor. The MCUXpresso for VS Code extension will open `launch.json` file in a dedicated editor, and highlight the name of the specific debug configuration.

![Debug configuration editing](./pictures/nxp-debug-configuration-editing.png)

## Changing toolchain

One important aspect is the toolchain management. This extension is able to identify existing MCUXpresso SDK or Zephyr installed toolchains, depending on the selected repository type, or new ones can be identified. A user can select the desired toolchain when creating a new project or adding a new toolchain.

![Toolchain selection](./pictures/nxp-import-toolchain.png)

Once the project is created, the toolchain selection is preserved in project settings, in JSON format in the file `mcux_include.json`. This file contains all variables for the `CMakePresets.json` file.

![Toolchain settings](./pictures/nxp-import-toolchain-settings.png)

From this point, the toolchain can be manually updated in this json file or using the *MCUXpresso for VS Code: Add/update build tool* from the command palette.

## Rename project

You can rename a project in MCUXpresso for VS Code by right-clicking the project and selecting 'Project -> Rename Project' from the context menu and updating the project name in the quick input dialog.

![Rename Project](./pictures/mcx-project-rename.png)

## Variables Reference

Variable substitution is supported in mcuxpresso-tools.json for defining paths (like: toolchainPath, sdk.path).

You can use environment variables, like:
`"toolchainPath": "%HOMEPATH%/.mcuxpressotools/arm-gnu-toolchain-12.2.rel1-mingw-w64-i686-arm-none-eabi"`.

The following predefined variables are supported:
- `${userHome}` - the path of the user's home folder
- `${workspaceFolder}` - the path of the current project
- `${workspaceFolderBasename}` - the name of the current project
- `${pathSeparator}` - the path separator used by the operating system

[home](Home)