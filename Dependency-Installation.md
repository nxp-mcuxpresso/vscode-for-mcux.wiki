In addition to the extension itself, some extra tools and software components are required for the full development flow within VS Code.

All of these dependencies are managed by the MCUXpresso Installer tool, designed to guide you through the installation process.
When clicking *Open MCUXpresso Installer* from *Quickstart Panel* view, if the extension does not find it, it will automatically download and start the tool.

Alternatively, you can download MCUXpresso Installer tool from the following links:
- [Windows](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.exe)
- [Ubuntu](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.deb.bin)
- [macOS](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.dmg)

After installation, the Installer layout can be found in the following locations:
- Windows: **%userprofile%\AppData\Local\Programs\MCUXpressoInstaller**
- Linux: **$HOME/MCUXpressoInstaller**
- macOS: The Installer is **a disk image file** (.dmg) and can be easily mounted in **/Applications** by dragging and dropping the Installer icon

>**Note:** The Installer does not require admin rights on any platform. Additionally, the installation with admin rights is prevented by default on Linux.

This will provide options to install: 
- [Python](https://www.python.org)/[west](https://docs.zephyrproject.org/latest/develop/west/index.html) to run scripts and understand complex repositories;
- [git](https://git-scm.com) for the ability to clone source repositories and add version control;
- [ninja](https://ninja-build.org), [cmake](https://cmake.org) for build process infrastructure;
- [Zephyr SDK](https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html) minimal bundle if you want to develop applications based on Zephyr. Also, some additional [libraries and tools](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) are required for build process;
- [GNU Arm Toolchain](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain) if you want to develop applications based on [MCUXpresso SDK](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-software-development-kit-sdk:MCUXpresso-SDK); on top of the toolchain, additional NXP libraries and headers are provided to facilitate various extra features like semihosting stubs, macros to create MTB support (for Cortex M0+), macros to allow code/data to be placed into alternate memory banks, etc;
- [LinkServer](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/linkserver-for-microcontrollers:LINKERSERVER), [Segger J-Link](https://www.segger.com/) and [PEmicro](https://www.pemicro.com) debug probes software support;
- [CMSIS-Toolbox](https://github.com/Open-CMSIS-Pack/cmsis-toolbox) to work with an Open-CMSIS-Pack environment.
- [MCUXpresso Configuration Tools](https://www.nxp.com/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-config-tools-pins-clocks-and-peripherals:MCUXpresso-Config-Tools) to allow developers to quickly build a custom SDK and leverage pins, clocks and peripherals to generate initialization C code or register values for custom board support.
- [MCUXpresso SEC Secure Provisioning Tool](https://www.nxp.com/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-secure-provisioning-tool:MCUXPRESSO-SECURE-PROVISIONING) to simplify generation and provisioning of bootable executables on NXP MCU devices.

MCUXpresso Installer involves a few steps, aiming to install (or upgrade to a minimal required version) the dependencies from above:

![MCUXpresso Installer](./pictures/nxp-installer.png)

You can select one or multiple items from the available list. Clicking the "Install" button will install those items that do not already exist at the required minimal versions:

## Software kits environments:
- **MCUXpresso SDK Developer** - it contains necessary dependencies for users targeting to develop applications based on [MCUXpresso SDK](https://mcuxpresso.nxp.com).
- **Zephyr Developer** - aims to create an environment for [Zephyr RTOS](https://www.zephyrproject.org/) based applications. Pip, west and other Python requirements are installed in a Python virtual environment located on:
    - Windows: %userprofile%/.mcuxpressotools/.venv
    - Linux and macOS: $HOME/.mcuxpressotools/.venv

## Additional individual components:
- [**MCUXpresso Configuration Tools**](https://www.nxp.com/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-config-tools-pins-clocks-and-peripherals:MCUXpresso-Config-Tools) - optimized for designing with Arm® Cortex®-M-based devices from NXP to allow developers to quickly build a custom SDK and leverage pins, clocks and peripherals to generate initialization C code or register values for custom board support
- [**MCUXpresso SEC Secure Provisioning Tool**](https://www.nxp.com/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-secure-provisioning-tool:MCUXPRESSO-SECURE-PROVISIONING) - simplify generation and provisioning of bootable executables on NXP MCU devices.
- [**Arm GNU Toolchain**](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain) - toolchain for MCUXpresso SDK development plus NXP extension pack used to provide extra functionalities (i.e. additional runtime libraries, semihosting, trace, multicore, etc.).
- **Arm GNU Toolchain add-ons** - NXP toolchain extension pack used to provide extra functionalities that can be used on top of an Arm GNU Toolchain distribution (i.e. runtime libraries, semihosting, trace, multicore, etc.). Although it is built and tested with a particular baseline version of Arm GNU Toolchain (which also gives this pack version number) it can be also copied on top of a user custom Arm GNU Toolchain version in order to benefit on all provided MCUXpresso for VS Code extension functionalities. To achieve this, be sure the content of this archive is unzipped and copied on top of the desired Arm GNU Toolchain root installed file layout.
- [**CMSIS-Toolbox**](https://github.com/Open-CMSIS-Pack/cmsis-toolbox) - aims to work with an Open-CMSIS-Pack environment.

## Debug probes software
- [**LinkServer**](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/linkserver-for-microcontrollers:LINKERSERVER) - NXP software for LinkServer based NXP debug probes (LPC-Link2, MCU-Link, ...).
- [**Segger J-Link**](https://www.segger.com/) - software support for SEGGER J-Link debug probes.
- [**PEmicro**](https://www.pemicro.com) - GDB server for PEmicro debug probes.

## Additional individual components:
- [**Arm GNU Toolchain**](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain) - toolchain for MCUXpresso SDK development plus NXP extension pack used to provide extra functionalities (i.e. additional runtime libraries, semihosting, trace, multicore, etc.) installed on both standalone Toolchain add-ons location and on top Arm GNU Toolchain installation.
- **Standalone Arm GNU Toolchain add-ons** - NXP toolchain extension pack used to provide extra functionalities that can be used on top of an Arm GNU Toolchain distribution (i.e. runtime libraries, semihosting, trace, multicore, etc.). Although it is built and tested with a particular baseline version of Arm GNU Toolchain (which also gives this pack version number) it can be also copied on top of a user custom Arm GNU Toolchain version in order to benefit on all provided MCUXpresso for VS Code extension functionalities. To achieve this, be sure the content of this archive is unzipped and copied on top of the desired Arm GNU Toolchain root installed file layout.
- [**CMSIS-Toolbox**](https://github.com/Open-CMSIS-Pack/cmsis-toolbox) to work with an Open-CMSIS-Pack environment

# Component status, version and updates

Each component indicates with a colored badge its update status as following:

- ![greenbadge](./pictures/nxp-installer-badge-green.png) **(green badge)**: component is up to date. Tooltip indicates each sub-component and its installed version.
![MCUXpresso Installer Component Updated](./pictures/nxp-installer-comp-updated.png)
- ![graybadge](./pictures/nxp-installer-badge-gray.png) **(gray badge)**: component or sub-component missing. Tooltip indicates each sub-component and its status and installed version. If this component is needed, select it and install it.
![MCUXpresso Installer Component Missing](./pictures/nxp-installer-comp-missing.png)
- ![yellowbadge](./pictures/nxp-installer-badge-yellow.png) **(yellow badge)**: component or subcomponent with an older version than the latest one available. Tooltip indicates sub-component installed version and newer available version. If this component is intended to be used, it is recommended to update it.
![MCUXpresso Installer Component Lower](./pictures/nxp-installer-comp-lower.png)
- ![redbadge](./pictures/nxp-installer-badge-red.png) **(red badge)**: component or sub-component does not meet minimum required version. Tooltip indicates sub-component installed version and required version. If this component is intended to be used, it is highly recommended to update it.
![MCUXpresso Installer Component Outdated](./pictures/nxp-installer-comp-outdated.png)

Once the installation process starts, a console with a progress bar will display the status and execution details. The colored badge status will also be updated at the end of installation process.

![MCUXpresso Installer Console](./pictures/nxp-installer-console.png)

The console output displays details of where a tool is downloaded from and also where it is installed.

![MCUXpresso Installer Console Destination Path](./pictures/nxp-installer-console-destination-path.png)

A check for component updates is available on toolbar, forcing a rescan of installed tools.

![MCUXpresso Installer Version Check](./pictures/nxp-installer-comp-check-updates.png)

In case of a successful installation, the previously selected components will become unselected. If the Installer has updated the environment variables, then a warning message will be displayed.

![MCUXpresso Installer Warning Env Variables](./pictures/nxp-installer-warn-env-variables.png)

In case of errors, the component selection remains active and the console will report the encountered issues. If the cause of error can be fixed by user, pressing again the "Install" button will restart the previous component selection.

The installer will skip previously installed components after finding the minimal version exists.

A context menu is available within the console area, to allow Select All / Copy and Clear operations over the generated log.

![MCUXpresso Installer Console Menu](./pictures/nxp-installer-console-menu.png)

# Dark/light theme

From the top toolbar, user can switch between dark and light themes.

![MCUXpresso Installer Theme Dark](./pictures/nxp-installer-theme.png)
![MCUXpresso Installer Theme Light](./pictures/nxp-installer-theme-light.png)

[home](Home)