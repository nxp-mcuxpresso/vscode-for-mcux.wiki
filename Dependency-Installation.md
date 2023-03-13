# MCUXpresso for VS Code Dependency Installation Tool

In addition to the extension itself, some additional tools and software components are required for the full development flow within VS Code.

All of these dependencies are managed by the MCUXpresso Installer tool, designed to guide you through the installation process and managing versions. The tool can be downloaded from:
- [Windows](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.exe)
- [Ubuntu](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.deb.bin)
- [macOS](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.dmg)

This will provide options to install: 
- [Python](https://www.python.org)/[west](https://docs.zephyrproject.org/latest/develop/west/index.html) to run scripts and understand complex repositories
- [git](https://git-scm.com) for the ability to clone source repositories and add version control 
- [ninja](https://ninja-build.org), [cmake](https://cmake.org) for build process infrastructure
- [Zephyr SDK](https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html) if you want to develop applications based on Zephyr. Also, some additional [libraries and tools](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) are required for build process
- [GNU Arm Toolchain](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain) if you want to develop applications based on [MCUXpresso SDK](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-software-development-kit-sdk:MCUXpresso-SDK); a set of libraries and headers are provided by NXP on top of this toolchain to facilitate various extra features like semihosting stubs, macros to create MTB support (for Cortex M0+), macros to allow code/data to be placed into alternate memory banks, [LinkServer](https://www.nxp.com/design/software/development-software/mcuxpresso-software-and-tools-/linkserver-for-microcontrollers:LINKERSERVER), [Segger J-Link](https://www.segger.com/) and [PEmicro](https://www.pemicro.com) debug probes software support.
- [Open-CMSIS-Pack](https://github.com/Open-CMSIS-Pack/cmsis-toolbox) toolbox to work with an Open-CMSIS-Pack environment

MCUXpresso Installer involves a few steps, aiming to install (or upgrade to a minimal required version) the dependencies from above:

![MCUXpresso Installer](./pictures/nxp-installer.png)

You can select one or multiple items from the available list. Clicking the "Install" button will be install those items that do not already exist at the required minimal versions:

## Software kits environments:
- **MCUXpresso SDK Developer** - it contains necessary dependencies for users targeting to develop applications based on [MCUXpresso SDK](https://mcuxpresso.nxp.com).
- **Zephyr Developer** - aims to create an environment for [Zephyr RTOS](https://www.zephyrproject.org/) based applications.
- **Open-CMSIS-Pack Developer** - installs a toolbox to read, modify and build projects based on the [Open-CMSIS-Pack](https://www.open-cmsis-pack.org/) standard for delivering software

## Additional individual components:
- **Segger J-Link** - software support for J-Link debug probes.
- **LinkServer** - NXP software for LinkServer based NXP debug probes (LPC-Link2, MCU-Link, ...).
- **Arm GNU Toolchain** - toolchain for MCUXpresso SDK development.

Once the installation process starts, a console with a progress bar will display the status and execution details.

![MCUXpresso Installer Console](./pictures/nxp-installer-console.png)

In case of a successful installation, the previously selected components will become unselected.

In case of errors, the component selection remains active and the console will report the encountered issues. If the cause of error can be fixed by user, pressing again the "Install" button will restart the previous component selection.

For new installation operations, the different component selections can be made.  The installer will skip previously installed components after finding the minimal version exists.

A context menu is available within the console area, to allow Select All / Copy and Clear operations over the generated log.

![MCUXpresso Installer Console Menu](./pictures/nxp-installer-console-menu.png)

From the top toolbar, user can switch between dark and light themes.

![MCUXpresso Installer Theme Dark](./pictures/nxp-installer-theme.png)
![MCUXpresso Installer Theme Light](./pictures/nxp-installer-theme-light.png)

## Offline Installer

If a machine is not connected to the internet, preventing access to the online files, an option exists to create an offline image and manually copy and use it on the offline machine:

- Start the Installer on a machine connected to the internet
- Select the components you want to install on the offline machine (Example: select *LinkServer* and *Arm GNU Toolchain*)
- Create the offline image from the Options menu.  Select *Create offline images* -> *choose desired target host OS*:

![MCUXpresso Installer Create Offline Image](./pictures/nxp-installer-createoffline.png)

- Wait for the image to finish being created.  This is indicated in the *MCUXpresso Installer* console along with the steps needed in order to use the image
- Copy all files from online machine directory: *MCUXpressoInstaller layout*/.cache/offline/*desired target host OS* 
- Paste all files to the target offline machine directory: *MCUXpressoInstaller layout*/.cache
- Start MCUXpresso Installer on the target machine and select and install the components as created in the offline image.

>**NOTE:** Some installation steps (the ones requiring active internet connection at install) are not included in the offline image (example: python modules). These are not addressed by the current offline image functionality.

[home](Home)