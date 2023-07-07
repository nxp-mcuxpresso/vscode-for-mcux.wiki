# <center> MCUXpresso for Visual Studio Code </center>
# <center> Getting Started with Zephyr & i.MX RT1060 </center>
### <center> August 9, 2023 </center>

# Zephyr Lab Guides with VS Code
This set of lab guides provide detailed steps to get started with Zephyr and the MCUXpresso extension for VS Code:
* Lab 0: [[Zephyr Lab Installation and Preparation]]
* Lab 1: [[Zephyr Lab Hello World]]
* Lab 2: [[Zephyr Lab Kconfig]]
* Lab 3: [[Zephyr Lab Debug]]
* Lab 4: [[Zephyr-Lab-Devicetree]]
* Lab Appendix: [[Zephyr Lab Revert Workspace]]

# Hardware Requirements
These labs are written for the evaluation board listed below.  However, these labs use sample applications in the Zephyr repository, and will easily run on other NXP boards supported in the Zephyr tree:
* [MIMXRT1060-EVKB](https://www.nxp.com/design/development-boards/i-mx-evaluation-and-development-boards/i-mx-rt1060-evaluation-kit:MIMXRT1060-EVKB)
* micro-USB cable
* This EVK integrates an on-board debugger, and the labs are written to use this debugger with the default OpenSDA CMSIS-DAP debug probe.

![MIMXRT1060-EVKB](./pictures/training-zephyr-MIMXRT1060-EVKB.png)

# Lab Notes
- File Paths - The lab steps are written for Windows 10.  The file paths used in these steps follow the guidelines in the [Zephyr Getting Started](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) documentation, to place the *zephyrproject* folder in the user path `c:\Users\<USER_NAME>\zephyrproject`.  These steps reference the user name **NXP**, so the path provided in the steps is `c:\Users\NXP\zephyrproject`.  Be sure to change this path to match your installation.
