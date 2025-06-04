Matter (previously known as Project CHIP) is a new single, unified, application-layer connectivity standard designed to enable developers to connect and build reliable, secure IoT ecosystems and increase compatibility among Smart Home and Building devices.

The purpose of this extension is to provide a full development flow experience, starting from installing tools, source repository, capability to create and manage projects, build and debug applications.

All functionalities described below have been tested using the NXP downstream Matter repository, version 1.4.0.0 or higher.

Matter is supported on Windows, Linux, and macOS.

## Dependencies

In addition to the extension itself, some extra tools and software components are required for the full development flow within VS Code.

Some of these dependencies are managed by the MCUXpresso Installer tool, others by the Bootstrap script and others must be manually managed by the user.

Dependencies installed by the MCUXpresso Installer tool:

![MatterInstaller](./pictures/nxp-matter-installer.png)

## Import remote source repository

*REMOTE* tab option in the IMPORT REPOSITORY view will allow the user to specify the details about the remote repository. 

![ImportRemoteRepo](./pictures/nxp-matter-import-repo-select-repo.png)

The default revision from the remote repository is selected. If another revision is needed, check the expanded list.

![ImportRemoteRevision](./pictures/nxp-matter-import-repo-select-revision.png)

After the repository is cloned, the extension will set up the environment by running the necessary scripts, first the checkout submodules script and then the Bootstrap script.

![BootstrapTask](./pictures/nxp-matter-run-bootstrap-task.png)

The imported Matter repository is displayed in the IMPORTED REPOSITORIES view.

![ImportRepositories](./pictures/nxp-matter-imported-repositories.png)

## Update repository

*Update repository* command can be used to run the setup scripts in order to update the environment.

![UpdateRepository](./pictures/nxp-matter-update-repository.png)

## Create project

Once a repository is imported, you can create your own application by importing an example from the repository. 

Open *Import Example from Repository* view and fill the required fields:
- **Choose a repository** - select a Matter repository. The listed repositories are the ones also available in IMPORTED REPOSITORIES view;
- **Choose a toolchain** - the listed ones are automatically identified by the extension. Pick a suitable one or use *Add toolchain path* option from the combobox;
- **Choose a board** - select a desired board. The listed ones are the ones available in the loaded Matter repository;
- **Choose a template** - select a desired project template you want to start with;

![ImportExample](./pictures/nxp-matter-import-example.png)

Once the project is created, it is added in PROJECTS view.
>**Note:** The created project is a "Repository" type application, the example is kept in the Matter repository. This is the only available application type so this is why the "App type" field is not visible as it is for other repositories having multiple options of project creation.

![ProjectsView](./pictures/nxp-matter-projects-view.png)

## Build project

Matter projects are built using GN build system, the default Matter build system.

### Build configuration

The *PROJECTS* view displays all available build configurations for each project. One is selected by default, any other can be selected using "Set as Default" option. Additionally, you can add, edit or delete a build configuration.

![Build configurations options](./pictures/nxp-matter-build-config-operations.png)

Open *Build Configuration* view and fill the required fields:

- **Name** - specify a desired build configuration name.
- **Build Directory** - specify a desired build directory name, location relative to the project path.
- **Target** - select a desired target from the provided list of supported targets. According to the selected option, additional GN arguments are passed to the build system. These options are embedded in the Matter framework.
- **Linked SDK Path** - specify the location of the SDK.
- **GN Extra Args** - specify additional GN args.

>**Note:** Linked SDK Path and GN Extra Args fields are optional. When the user does not provide a location for the linked SDK, the default one (which is located in the Matter repository) is used.

### Build command

Use the *Build Selected* button to start building the project.

![BuildProject](./pictures/nxp-matter-build-button.png)

If the SDK for the used target could not be detected because it was not already cloned and could not be found at its default location, the extension will allow the user to clone it from NXP GitHub.

![CloneSDK](./pictures/nxp-matter-clone-sdk.png)

A custom SDK path can also be set using the *Linked SDK* build configuration option.

![Build configurations view options](./pictures/nxp-matter-build-config-all-options.png)

After the SDK is detected (provided by user or cloned from GitHub at the default location), the extension starts building the project.

![BuildTask](./pictures/nxp-matter-build-task.png)

## Flash

### Flash selected target command

Quick access links to program the flash or to fully erase the flash are available on the project context menu.

![FlashSelectedTarget](./pictures/nxp-matter-flash-command.png)

![FlashSelectFile](./pictures/nxp-matter-flash-command-select-file.png)

For more detailed instructions see [Flash NXP GitHub Documentation](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Flash).

## Debug

### Pre flash actions option
The extension can automatically run the pre flash actions specific to the used platform only when debugging a project if the user sets the *skipPreflashActions* option from *launch.json* file to false. By default, the execution of the pre flash scripts is disabled and the user must enable it when needed.

![FlashPreFlashOption](./pictures/nxp-matter-pre-flash-actions-option.png)

The pre flash scripts are located in the Matter metadata repository. Some examples of pre flash actions are: loading factory data, loading a secondary stage bootloader (SSBL), loading radio firmware (NBU), writing image directories needed by SSBL.
>**Note:** The Matter metadata repository is located inside the Matter repository in *matter-vscode-for-mcux* directory.

The board must be in ISP in order to successfully execute the pre flash scripts.

![FlashPreFlashISP](./pictures/nxp-matter-pre-flash-isp-mode.png)

After following the above steps to place the board in ISP mode, try to execute the pre flash scripts again:

![FlashPreFlashISP](./pictures/nxp-matter-pre-flash-output.png)

After executing the pre flash scripts, it is recommended to set *skipPreflashActions" option to its initial "true" value, as after reset, the board is no longer in ISP mode so subsequent pre flash trials might fail.

### Debug project command
Use the *Debug* button to start debugging the project.

![DebugButton](./pictures/nxp-matter-debug-button.png)

![DebugSession](./pictures/nxp-matter-debug-session.png)

## Image Info

Choose a project which already has a built configuration target and use the "Load Artifact" button and select the build artifact file to use. 

For more detailed instructions see [Image Info NXP GitHub Documentation](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Image-Info).

![ImageInfoSelectFile](./pictures/nxp-matter-image-info-select-file.png)

![ImageInfoView](./pictures/nxp-matter-image-info.png)


## ZAP Tool

To open Zap Tool go to the context menu of the project and select "Open with Zap Tool" under the "Configure" group.

![Zap tool configure option](./pictures/nxp-matter-open-zap-command.png)

If multiple zap files are found, please select which zap file to be opened with Zap Tool.

![Zap tool configure option](./pictures/nxp-matter-select-zap-file.png)

![Zap tool](./pictures/nxp-matter-zap-tool.png)

If the zap file will be modified, the corresponding matter file will be automatically regenerated at build time as a pre-build step. 

![Zap tool](./pictures/nxp-matter-regenerate-matter-file.png)

## Troubleshooting

For answers to common issues you may encounter when using Matter with the MCUXpresso for VS Code extension, please check [Matter Troubleshooting Guide](Matter-Troubleshooting).

[home](Home)