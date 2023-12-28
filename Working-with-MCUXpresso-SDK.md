NXP provides a large series of open source drivers, middleware, and reference example applications to speed your software development. These come in different flavors:

- *[GitHub](https://github.com/NXPmicro/mcux-sdk)* repository

- Zip package SDK built upon preferred HW target, host OS, toolchain at *[MCUXpresso SDK](https://mcuxpresso.nxp.com/en/welcome)*

- Open-CMSIS-Pack standard for software delivery.  Packs can be browsed/selected within supported IDEs and then downloaded locally from a dedicated NXP server.

MCUXpresso for VS Code offers the possibility to install and use these sources with this extension.

## Import remote Git repository

A special tab option on the Import repository view will allow the user to specify the details about the remote repository.

![Install remote SDK](./pictures/nxp-import-sdk-remote.png)

Once this process is finished, INSTALLED REPOSITORIES will display all downloaded SDKs from that repository.

![Installed remote SDK](./pictures/nxp-view_installed_sdk.png)

By default, "main" revision is set. If other revision is needed, check the expanded list.

![Install revision SDK](./pictures/nxp-sdk-revisions.png)

>**Note:** In order to speed up the import process, the default operation does not clone entire examples content but only names in order to offer to the user the possibility to select them. The example sources are then downloaded only when a specific example template is used to create a project. Still, if you want a full download from the beginning (keep in mind that this will take an increased amount of time) just select *Clone all examples* checkbox.

![Clone examples](./pictures/nxp-import-sdk-clone.png)

## Import standalone MCUXpresso SDK zip archive

Another possibility is to install an MCUXpresso SDK from a zip archive (Downloaded from *[MCUXpresso.NXP.com](https://mcuxpresso.nxp.com/en/welcome)*).

![Install archive SDK](./pictures/nxp-import-sdk-archive.png)

The extension will check for compatibility issues, then extract the archive at the specified location. If the user chooses to use the "Create Git repository" option a git repository will be initialized at the SDK location, with the branch name `SDK_<version>.<name>`. Afterwards, a git commit will be performed with all of the files present in the SDK.

Archive SDKs also have an update branch which will be created after these steps. The branch is tagged from the main SDK branch.

Having a Git repository that contains the SDK source code allows the users to keep track of the changes they made in the SDK source code and to switch between SDK versions, however the option of handling the git repository on their own is also available.

## Import MCUXpresso SDK using SDK Builder

It is also possible to import an MCUXpresso SDK archive directly from the extension, using the SDK Builder.

![SDK Builder](./pictures/nxp-import-sdk-builder.png)

After selecting a package (which can be either a board or a device) and a version, information regarding the SDK package will be displayed.

![SDK Builder Package Information](./pictures/nxp-import-sdk-package-info.png)

The view will display the related boards and devices of the selected package, along with a description and an image, if available. Additional information can be obtained by visiting the *"View on NXP.com"* hyperlink, present under the package description.

Similar to a local MCUXpresso SDK archive, the option to create a Git repository is also available.

The license of the package can be inspected by clicking on the *license* hyperlink. A new window with a preview will be opened on the side.

![SDK Builder License Preview](./pictures/nxp-import-sdk-license.png)

After agreeing to the license, the selected package will be downloaded and will undergo the same import process as the local archive.

## Create, build and debug the project

For creating, building and debugging the project, the standard steps described in [create project](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Create-Project), [build](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Create-Project#build-project) and [debug](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Debug) documentation sections should be followed.

## Component management

Each project has a "Manage Components" option for viewing and managing all MCUXpresso SDK available components. "Manage Components" option can be accessed from the icon next to the project or from the projects's context menu under the "Configure" group options.

![Manage components](./pictures/nxp-manage-components.png)

![Manage components menu](./pictures/nxp-manage-components-alt.png)

A view with the list of all the available components will become open, just select the needed component(s) and press "OK" to add them to your application.

![Select components](./pictures/nxp-select-components.png)

The component will be added in the component list inside CMakeLists.txt file.

## Component management (Modern CMake)

The support for Modern CMake is available starting with MCUXpresso SDK version 2.14.

When a component is selected for a project, its dependencies are also added. This can be checked in "config.cmake" file.

![Select component](./pictures/nxp-select-component-modern-cmake.png)

![Config cmake](./pictures/nxp-config-cmake.png)

If one of the selected components is not compatible with the other used components, an error message is displayed.

![Dependencies error](./pictures/nxp-dependencies-error.png)

When this happens, the user can investigate the issue by checking the dependencies of the selected components in the manifest file. The manifest file is located in the MCUXpresso SDK repository.

Example: project "lpcxpresso55s69_hello_world", component "middleware_sdmmc_host_sdif_interrupt" and component "middleware_sdmmc_host_sdif_freertos".

Manifest file:
![Dependencies manifest file](./pictures/nxp-dependencies-manifest.png)

If "middleware_sdmmc_host_sdif_interrupt" component was already added, then "middleware_sdmmc_host_sdif_freertos" component cannot be added.

## Changing floating point type

Project configuration options offers possibility to change the floating point ABI for MCUXpresso SDK based projects. If needed to do so, go to project's context menu, select Configure -> Set Floating Point Type and select from the available list displayed.

![Floating point](./pictures/nxp-floating-point.png)

This change will be saved in the ./.vscode/cmake-kits.json file as FPU_TYPE and FPU_ABI cmakeSettings. Simply remove these to settings in order to revert to the default project options (if needed to identify this, search for set_floating_point function in ./__repo__/tools/cmake_toolchain_files/mcux_config.cmake file).

## Changing library type

Configuration options provide option to switch C/C++ library type. Select Configure -> Set Library Type from project context menu. This will allow selecting from the available library types (Newlib and Newlib-nano at the type of writing this).

![Library type](./pictures/nxp-library-type.png)

This change will be saved in the ./.vscode/cmake-kits.json file as LIBRARY_TYPE cmakeSettings. If needed to identify details on how the library type option is used, follow set_library function in ./__repo__/tools/cmake_toolchain_files/mcux_config.cmake file.

## Changing toolchain for an existing project

When importing a project or an example from the repository you are required to choose a toolchain to be associated to the project, but you may also change the toolchain for an existing project. To do this go to the context menu of the project, select "Configure" and then "Associate Toolchain", you should now see the available toolchain options and select the desired value.

![Associate toolchain](./pictures/nxp-associate-toolchain.png)

[home](Home)
