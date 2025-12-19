# Working with Matter

Matter (previously known as Project CHIP) is a new single, unified, application-layer connectivity standard designed to enable developers to connect and build reliable, secure IoT ecosystems and increase compatibility among Smart Home and Building devices.

The purpose of this extension is to provide a full development flow experience, starting from installing tools, source repository, capability to create and manage projects, build and debug applications.

All functionalities described below have been tested using the Matter MCUXpresso SDK repository, version 1.4.2 or higher.

>**Note:** MCUXpresso for VS Code extension version 25.11 introduced Matter integration aligned with the MCUXpresso SDK architecture and added NXP support for Matter version 1.4.2, where Matter is considered as a middleware and functions as an SDK component within the MCUXpresso SDK repository. Prior to this extension version, NXP Matter was a separate repository, available at [Matter GitHub link](https://github.com/NXP/matter) and required specific integration steps. Please be aware that the legacy Matter architecture is no longer maintained but remains supported in the extnesion. Users are recommended to migrate to the new MCUXpresso SDK architecture.

Matter is supported on Windows, Linux, and macOS.

## Dependencies

In addition to the extension itself, some extra tools and software components are required for the full development flow within VS Code.

Some of these dependencies are managed by the MCUXpresso Installer tool, others by the Bootstrap script and others must be manually managed by the user.

Dependencies installed by the MCUXpresso Installer tool:

![MatterInstaller](./pictures/nxp-matter-installer.png)

## Import remote source repository

*REMOTE* tab option in the IMPORT REPOSITORY view will allow the user to specify the details about the remote repository. 

![ImportRemoteRepo](./pictures/nxp-matter-import-repo-select-repo.png)

>**Note:** On Windows, it is recommended to clone the repository as close as possible to the C: drive directory (e.g., `C:\matter`) to avoid potential issues with long file paths that may exceed Windows path length limitations.

The default revision from the remote repository is selected. If another revision is needed, check the expanded list.

![ImportRemoteRevision](./pictures/nxp-matter-import-repo-select-revision.png)

The default west manifest file will be used to clone the repository with all necessary dependencies and submodules. To select another manifest file, check the `Use custom manifest file` option and select the desired file from the drop-down list. For example, to clone only the minimal set of SDK components required for Matter, use the custom `west_matter_minimal.yml` manifest file.

![ImportManifestFile](./pictures/nxp-matter-select-manifest-file.png)

After the repository is cloned, the extension will set up the environment by running the Bootstrap script.

![BootstrapTask](./pictures/nxp-matter-run-bootstrap-task.png)

The imported Matter repository is displayed in the IMPORTED REPOSITORIES view.

![ImportRepositories](./pictures/nxp-matter-imported-repositories.png)

## Update repository

*Update repository* command can be used to synchronize your local repository with the latest changes from the remote repository.

![UpdateRepository](./pictures/nxp-matter-update-repository.png)

## Setup environment (Run Bootstrap Script command)

*Run Bootstrap Script* command can be used to run the setup script, to install required Python dependencies for the Matter environment and ensure all development tools are properly configured. This script additionally installs the ZAP Tool.

![BootstrapCommand](./pictures/nxp-matter-run-bootstrap-command.png)

![BootstrapTask](./pictures/nxp-matter-run-bootstrap-task.png)

## Create project

Once a repository is imported, you can create your own application by importing an example from the repository. 
Go to *Import Example* viewer as explained on [Create project](Create-Project) and fill the required fields:
- **Choose a repository** - select a Matter repository. The listed repositories are the ones also available in IMPORTED REPOSITORIES view;
- **Choose a board** - select a desired board. The listed ones are the ones available in the loaded Matter repository;
- **Choose a template** - select a desired project template you want to start with;
- **Application type** - select the desired application type, choose "Repository application" if you want to use the application directly in the repository folder (example's sources will not be copied), choose "Freestanding application" if you want to keep the application in a user provided location (example's sources will be copied);
- **Choose a toolchain** - the listed ones are automatically identified by the extension. Pick a suitable one or use *Add toolchain path* option from the combo box;

![ImportExample](./pictures/nxp-matter-import-example.png)

## Build project

Matter projects are built using CMake build system.

For building the project, the standard steps described in [Build project](./Create-Project.md#build-project) section should be followed.

### Build configuration

The *PROJECTS* view displays all available build configurations for each project. One is selected by default, any other can be selected using "Set as Default" option. Additionally, you can add, edit or delete a build configuration.

![Build configurations options](./pictures/nxp-matter-build-config-operations.png)

Open *Build Configuration* view and fill the required fields:

- **Name** - specify a desired build configuration name.
- **Build Directory** - specify a desired build directory name, location relative to the project path.
- **Config File** - specify a custom configuration file. [Documentation](./Working-with-MCUXpresso-SDK.md#changing-configuration-file) for changing configuration file.
- **CMake Extra Args** - specify additional CMake args.

>**Note:** For detailed information about available build configurations and their specific options, please refer to the README file of your example project.

## Changing toolchain for an existing project

When importing a project or an example from the repository you are required to choose a toolchain to be associated to the project. The associated toolchain can be modified later for an existing project. To change it, right-click on the project, navigate to "Configure", and select "Associate Toolchain". For more details, please refer to the [Toolchain Management Documentation](./Create-Project.md#toolchain-management).

## Flash

### Flash selected target command

Quick access links to program the flash or to fully erase the flash are available on the project context menu.

For more detailed instructions see [Flash NXP GitHub Documentation](./Flash.md).

## Debug

### Debug project command
Use the *Debug* button to start debugging the project.

For more detailed instructions see [Debug NXP GitHub Documentation](./Debug.md).

## Image Info

Choose a project which already has a built configuration target and use the "Load Artifact" button and select the build artifact file to use. 

For more detailed instructions see [Image Info NXP GitHub Documentation](./Image-Info.md).

![ImageInfoSelectFile](./pictures/nxp-matter-image-info-select-file.png)

![ImageInfoView](./pictures/nxp-matter-image-info.png)


## ZAP Tool

To open ZAP Tool go to the context menu of the project and select "Open with ZAP Tool" under the "Configure" group.

![ZAP tool configure option](./pictures/nxp-matter-open-zap-command.png)

If multiple ZAP files are found, please select which ZAP file to be opened with ZAP Tool depending on the configuration that you target to build.

![ZAP tool configure option](./pictures/nxp-matter-select-zap-file.png)

![ZAP tool](./pictures/nxp-matter-zap-tool.png)

If the ZAP file will be modified, the corresponding Matter file will be automatically regenerated at build time as a pre-build step. 

![ZAP tool](./pictures/nxp-matter-regenerate-matter-file.png)

## Kernel Configuration (guiconfig)

To open Kernel Configuration Tool go to the context menu of the project and select "Open Kconfig GUI Configuration" under the "Configure" group.

![Guiconfig command](./pictures/nxp-matter-guiconfig-command.png)

![Guiconfig tool](./pictures/nxp-matter-guiconfig.png)

## Project Integrated Terminal

Open MCUXpresso Terminal specific for the project using project menu -> Open in Integrated Terminal.

The opened MCUXpresso terminal will have the environment completely configured for the project and the associated repository type, including system specific variables, virtual python environment (if available), utility tools access (i.e. west, available debug probe software).
Example command to build the project appears in green. The command is constructed specific for the project and it can be used as is for a quick west build.

![Build in terminal](./pictures/nxp-matter-terminal-build-project.png)

## Matter documentation and Troubleshooting

For comprehensive documentation and solutions to common issues when developing with Matter, please refer to the [Matter documentation](https://docs.mcuxpresso.nxp.com/matter).

