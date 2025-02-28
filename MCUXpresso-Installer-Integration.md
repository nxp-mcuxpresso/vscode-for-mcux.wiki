The MCUXpresso for VS Code extension provides a robust integration with the MCUXpresso Installer for automatic dependency verification.

## Prerequisites
The integration requires at least extension version 25.02 and MCUXpresso Installer version 24.12.

## Automatic Dependency Verification
Upon opening VS Code, the integration will check if all core dependencies are installed and up to date. If any dependencies do not fulfill the required criteria an error message will appear.

![Automatic dependency check](./pictures/nxp-inst-integration-err-msg.png)

Additionally, the extension icon will also be updated with a badge that counts the number of missing or outdated dependencies.

![Dependency Check Badge](./pictures/nxp-inst-integration-update-badge.png)

In the case that all dependencies are up to date, no message or badge will appear.

To disable automatic dependency verification, disable **Dependencies: Check Tool Dependencies On Startup** option in settings.

![Check Tool Dependencies On Startup](./pictures/nxp-inst-integration-check-on-startup.png)

## Manual Dependency Verification

Dependencies can also be checked manually by running the `Check core dependencies` command. This command can be accessed either from the command palette or from the Quickstart Panel by **hovering** on the `Open MCUXpresso Installer` option and clicking on the last icon (representing a tree).

![Manually check core dependencies](./pictures/nxp-mcuxpresso-inst-quickstart-check-dep.png)

## Core dependencies
Core dependencies are dependencies that are required for all workflows. These include:

* CMake
* Git
* Ninja
* Python
* Pip
* Zephyr West Tool