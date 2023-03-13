# Create and Import Project

"Projects" view provides a suite of posibilities for creating or importing an application. Also, this view is responsible to manage the created projects in order to build, debug, remove existing ones.

## Import a project from source repository

Once a [source repository](Install-Repository) is available in MCUXpresso for VS Code, you can create your own application by importing an example from the repository.

You have several options to open the wizard to create a project:
1. Select the desired available repository within "Installed Repositories" view, right-click on it and select "Import Example Application from an Installed Repository" or
2. From "Projects" view (in case it has no projects yet) press "Import Example from Repository" button or
3. From "Projects" view toolbar select "Import Example Application from an Installed Repository" option.

![Import Example](./pictures/nxp-import-example-application.png)

Selecting one of the above options will open a wizard with few steps to follow until the project can be generated.

![Import Example Wizard](./pictures/nxp-import-sdk-example-wizard.png)

You then have to fulfill some required fields:
- **Choose a repository** - select from the installed source repository (can be MCUXpresso, Zephyr, Open-CMSIS-Pack or a custom one)
- **Choose a toolchain** - select one of the already installed toolchains
- **Choose a board** - select one listed here (the ones available within the selected repository)
- **Choose a template** - this is the list of available project templates for selected repository/board from above
- **Application type** - (for Zephyr only) choose "Repository application" if you want to use the application directly in the repository folder (example's sources will not be copied), "Freestanding application" if you want to keep the application in the MCUXpresso's workspace (example's sources will be copied) or "Workspace application" if you want to generate the project in the repository workspace (see [Zephyr Application Development](https://docs.zephyrproject.org/latest/develop/application/index.html) for details); check with [Zephyr on MCUXpresso for VS Code](Working-with-Zephyr) for mode details on the additional wizard fields
- **Name** - project name. This will be further referred in the workspace. If the project's name already exists, an error will indicate this
- **Location** - path for the project. The path will be created if not exists
- **Open readme file after project is imported** - this option will open existing example readme in case it exists (when the project will be created, after pressing "Create" button); this option is unchecked by default


## Import an existing project

Import an existing MCUXpresso project by selecting one of the following options:
1. From "Projects" view (in case it has no projects yet) press "Import MCUXpresso for VS Code Project" button or
2. From "Projects" view toolbar select "Import MCUXpresso for VS Code Project" option.

![Import Project](./pictures/nxp-import-project.png)

From the wizard, select the existing project (choose from archived or folder project options).

![Import Project Wizard](./pictures/nxp-import-project-wizard.png)

## Export a project

An existing project can be exported to an archive. This can be achieved by selecting a project, open context menu and select Project -> Export MCUXpresso Project Archive.

![Export Project Archive](./pictures/nxp-export-project.png)

You'll be asked then to provide a path where the archive will be generated. The default is the path where the project is located.


## Import an MCUXpresso IDE (Eclipse based) project

This option allows to import an existing project from MCUXpresso IDE (Eclipse based). Select from one of the 2 options:
1. From "Projects" view (in case it has no projects yet) press "Import Project" button (see the section above) or
2. From "Projects" view toolbar select "Import Project" option.

Be sure your MCUXpresso IDE project was already compiled for the build configurations (debug, release, ...) you need to convert.

>**Note**: At the time of writing this documentation, the redlib library type is not supported. So be sure your MCUXpresso IDE project is build using Newlib or Newlib_nano library types. Otherwise, the converter will report an error about this missing conversion option.

When the import wizard will open and an MCUXpresso IDE project is selected, you'll be then asked to provide:
- **Import path** - the root MCUXpresso IDE project path where .cproject and .project files are located. If the selected project is identified as a valid MCUXpresso IDE project, this will be reported with a label, right before this field selection (see on the picture below)
- **Destination** - a folder where you want to have generated the MCUXpresso for VS Code project
- **Choose a repository** - the software repository you want to associate with (for instance, if your MCUXpresso IDE was created based on MIMXRT1170-EVK SDK, select a MIMXRT1170-EVK SDK standalone or Github based software repository available in your MCUXpresso for VS Code installation)
- **Choose a toolchain** - choose from available/installed ones a toolchain that will be used for further build process

![MCUXpresso IDE import project wizard](./pictures/nxp-import-project-ide-wizard.png)

At the end, press Import and a full MCUXpresso for VS Code project will be generated.

## Build configuration

The Projects view displays all available build configurations for each project. One is selected by default, any other can be selected using "Set as Default" option.

![Build configurations](./pictures/nxp-build-configurations.png)

Additionally, you can add, edit or delete a build configuration.

![Build configurations options](./pictures/nxp-build-configuration-operations.png)

## Build project

The next step is to build the executable file. Use **Build Selected** option from toolbar or right click on the desired project and select **Build selected**. This will start building the selected build configuration. The output generated files can be found in the VS Code Explorer view.

![Build option](./pictures/nxp-build.png)

## Changing toolchain

One important aspect is the toolchain management. This extension is able to identify existing MCUXpresso SDK or Zephyr installed toolchains, depending on the selected repository type, or new ones can be identified. A user can select the desired toolchain when creating a new project or adding a new toolchain.

![Toolchain selection](./pictures/nxp-import-toolchain.png)

Once the project created, the toolchain selection is preserved in project settings, in json format.

![Toolchain settings](./pictures/nxp-import-toolchain-settings.png)

From this point, the toolchain can be manually updated in this json file or using the *MCUXpresso for VS Code: Add/update build tool* from the command palette.


## Binary utilities

Context menu on the object or executable files provides various operations that can be done using different binary utilities:
- **Create binary** - generates the binary format file invoking *objcopy* utility
- **Create hex** - generates the hex format file invoking *objcopy* utility
- **Create S-Record** - generates the hex format file invoking *objcopy* utility
- **Disassemble** - generates the disassemble file invoking *objdump* utility and opens it in the editor
- **ELF Information** - generates some information about the elf using *readelf* utility
- **Size** - generates size information on elf using *size* utility
- **Image Info** - generates static callgraph and memory details with types, usage, sections and symbols of the selected binary files. Follow [Image Info](Image-Info) section for details.

![Binary utilities](./pictures/nxp-build-binary-utilities.png)


## Component management

Each project has a "Manage Components" option for viewing and managing all SDK available components. "Manage Components" option can be accessed from the icon next to the project or from the projects's context menu under the "Configure" group options.

![Manage components](./pictures/nxp-manage-components.png)
![Manage components menu](./pictures/nxp-manage-components-alt.png)

A view with the list of all the available components will become open, just select the needed component(s) and press "Ok" to add them to your application.

![Select components](./pictures/nxp-select-components.png)

The component will be added in the component list inside CmakeList.

[home](Home)