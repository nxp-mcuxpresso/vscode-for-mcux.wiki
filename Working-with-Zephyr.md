Zephyr is a small real-time operating system for connected, resource-constrained and embedded devices supporting multiple architectures, published on the [Zephyr Project website](https://www.zephyrproject.org).

The purpose of this extension is to provide a full development flow experience, starting from installing tools, source repository, capability to create and manage projects, source configuration management, build and debug applications.

## Install dependencies

Some dependencies are needed to install in order to work with Zephyr environment. The instructions to get all needed tools are described in *Install* sections in the [Zephyr official documentation]( https://docs.zephyrproject.org/latest/develop/getting_started/index.html).

For convenience, MCUXpresso Installer offers a one step installation process for all these dependencies.

![Install Zephyr dependencies](./pictures/nxp-installer-zephyr.png)

## Import remote source repository

Similar with MCUXpresso SDK, *REMOTE GIT* tab option on the *Import repository* view will allow the user to specify the details about the remote repository.

![Install remote Zephyr](./pictures/nxp-import-zephyr.png)

By default, the revision of the latest Zephyr release is selected. If other revision is needed, check the expanded list.

![Install revision Zephyr](./pictures/nxp-zephyr-revisions.png)

## Create and build a project

Go to *Import Example* viewer as explained on [Create and build project](Create-Project).
Fulfill the fields considering Zephyr specific elements:
- **Choose a repository** - select a Zephyr repository. The listed repositories are the ones also available in *INSTALLED REPOSITORIES* area;
- **Choose a toolchain** - the listed ones are automatically identified by the extension. Pick a suitable one or use *Add toolchain* path option from the combobox;
- **Choose a board** - select a desired board (the listed ones are the ones available in the loaded Zephyr repository);
- **Choose a template** - select a desired project template you want to start with;
- **Application type** - select the desired application type, choose "Repository application" if you want to use the application directly in the repository folder (example's sources will not be copied), choose "Freestanding application" if you want to keep the application in a user provided location (example's sources will be copied) or "Workspace Application" if you want to keep the application in the workspace;
- **Name** - set a desired name for the project;
- **Location** - set a desired project path (this option is specific to freeestanding application type).

![Zephyr import example](./pictures/nxp-zephyr-import-example.png)

Once the project is created, you can simply press *Build* button as described on [Create and build project](Create-Project) section.

For *debug* configuration the compiler optimizations are now disabled by default.
Also each build type (example: *debug*, *release*... ) can use a different configuration file thus allowing different configuration options.
In order to modify those configuration options you can either go to the [Kconfig graphical interface for Zephyr kernel configuration](#kconfig-graphical-interface-for-zephyr-kernel-configuration) or you can go the **Projects** view, and under the **Build Configurations** press the edit button to view the build configuration definition.

![Zephyr edit build configuration](./pictures/nxp-zephyr-debug-type-edit.png)

You can then identify the configuration file used for each build type.

![Zephyr locate configuration files](./pictures/nxp-zephyr-buildtype-config-files.png)

## Devicetree View

Once a project is built, simply select *DEVICE TREE* from main's MCUXpresso extension view and press *Refresh*. This will create a full tree of nodes, with the ability to open the source once a node is selected.

![Device Tree Viewer](./pictures/nxp-zephyr-dts.png)

In-depth usage of the devicetree view is described in the [Devicetree view](Device-Tree) section.

## Kconfig graphical interface for Zephyr kernel configuration

Zephyr kernel configuration configuration can be changed by editing zephyr/.config in the application build directory or via UI by using Kconfig graphical interface.

![Zephyr open kernel configuration](./pictures/nxp-zephyr-open-kernel_configuration.png)

To open Kconfig graphical interface go to the project's context menu and select "Open Zephyr Kernel Configuration" under the "Configure" group. If the project is newly created and the build directory doesn't exist it will be created before opening the KConfig interface.

![Zephyr KConfig interface](./pictures/nxp-zephyr-kconfig.png)

## Changing the associated Zephyr SDK for an existing project

When importing a project or an example from the repository you are required to choose a Zephyr SDK to be associated to the project, but you may also change the Zephyr SDK for an existing project. To do this go to the context menu of the project, select "Configure" and then "Associate Zephyr SDK", you should now see the available Zephyr SDKs options and select the desired value.

![Zephyr Associate SDK](./pictures/nxp-zephyr-associate-sdk.png)

## Debug the project

For debugging the project, the standard steps described in [debug](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Debug) documentation section should be followed.

[home](Home)