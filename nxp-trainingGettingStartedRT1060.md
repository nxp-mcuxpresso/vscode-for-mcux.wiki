
# <center> MCUXpresso for Visual Studio Code </center>
# <center> i.MX RT1060 Sample Projects </center>
### <center> Rev 1.0, June 13, 2023 </center>


# 1	Objectives
In this lab, you will learn
- NXP development steps within Visual Studio Code  
- Install software repository for NXP i.MX RT1060 Evaluation Kit
- Build the hello_world example for the i.MX RT1060 
- Flash and run application
- RTOS Project thread awareness tools
- Explore Debug capabilities using Visual Studio Code

# 2	Pre-Requisites
This sample project lab is written for Windows10, but MCUXpresso for Visual Studio Code can also be easily installed on MacOS and Linux.
*	Follow software installation from AMF-ENT0T4504-VS-Code-with-SDK-Installation.pdf 
*	Download or receive MCUXpresso SDK for i.MX RT1060 EVK. (SDK_2_13_0_MIMXRT1060.zip)

# 3	Hardware Requirements
*   i.MX RT1060 Evaluation Kit (MIMXRT1060-EVK)
*	1 Micro-USB cable

# 4	Preparing the Hardware
This lab targets the NXP i.MX RT1060 cross-over microcontroller evaluation kit.  The kit provides a rich set of connected peripherals to help evaluate the device.  It includes an on-board Debug Probe.  The debug probe is pre-programmed with CMSIS-DAP firmware for this lab.  To display debug messages in the examples, the lab connects to the comm port available through the same debug probe.  
## 4.1	Connecting to Evaluation Kit
The following image and instructions will help properly setup your hardware:

![Board Image](./pictures/training-gettingstarted-board.png)

#### Power, Debug and Comm Port
Connect one end of the USB cable to the PC running Visual Studio Code with the MCUXpresso extension.  Connect the other end of the USB micro cable to the J1 USB connector on the Evaluation Kit.  The LEDs on the Evaluation Kit will indicate power is applied.

# 5	Running “Hello World” Project
This lab section covers how to import a new NXP microcontroller example project into Visual Studio Code.  Helpful steps are included to improve the development experience.
## 5.1	Add NXP SDK
The NXP extension adds tools to help add software repositories into the Visual Studio Code workspace.  The software repository can be provided from three sources:  Remote git url;  NXP MCUXpresso SDK archive file;  Existing git folder.  This section will import the MCUXpresso SDK for the i.MX RT1060 cross-over microcontroller using the SDK archive file  provided as Pre-requisite .

1.	Click “Import Repository” button in the INSTALLED REPOSITORIES pane.  A button is visible before the first repository is added.  In the future, users can click the ‘+’ symbol in the top right of the Installed Repositories section for adding repositories.

    ![Import Repository](./pictures/training-getstarted-5-1-2.png)
2.	Select the “LOCAL ARCHIVE” option to import the provided i.MX RT1060 SDK archive file. 

3.	Browse to the location of the i.MX RT1060 SDK file for the “Archive” entry.  (In the Downloads folder)


4.	Browse to a folder to be a common “Destination” to store SDKs.  (i.e. C:\Users\NXP\VS-Code-Projects\)
Enter a name for the new SDK, in this case \SDK_2_13_0_MIMXRT1060

    ![RepositoryDetails](./pictures/training-getstarted-5-1-2-3-4-5.png)

5.	Click Import.  The i.MX RT1060 SDK is extracted to the local folder and added to your INSTALLED REPOSITORIES pane.

    ![ExtractingRepository](./pictures/training-getstarted-5-1-5.png)

**_NOTE:_** The current extension requires an NXP SDK to be v2.13.0 or newer.

## 5.2	Import Example Project
The NXP extension provides a PROJECTS pane to help developers import projects into their workspace.   The user has three sources for importing a new project: a Repository; an existing local project; an archived project.  This section will import an i.MX RT1060 example from the SDK just added to the INSTALLED REPOSITORIES pane.
1.	Click Import Example from Repository.  A button is visible when no projects are in the current workspace.  In the future, the symbols in the top right of the Projects section can be used to import additional projects.  Click ‘II\’ symbol to add Repository Examples.  Click ‘[+]’ symbol to import projects on the PC that were created earlier by the MCUXpresso for VS Code extension.  Click the ‘[ ]’ symbol to import a project in an archive file created earlier by the MCUXpresso for VS Code extension.

    ![ImportExampleProject](./pictures/training-getstarted-5-2-1.png)
 
2.	Fill out the appropriate information in the “Import Example from Repository” window.
Click “Choose a repository” to select from a list of available/installed repositories.
Select SDK_2_13_0_MIMXRT1060.
3.	Click “Choose a toolchain” to select from a list of available build tools.  The MCUXpresso Installer provides a default option of “gcc-arm-none-eabi-10.3”.  The tool also looks in other default locations for MCUXpresso IDE installations.  These may be listed as alternative options for GNU Arm toolchains. Select the “gxx-arm-non-eabi-10.3” option.
4.	Click “Choose a board” to view the boards supported in the selected repository.  Longer list of boards can be filtered by typing in the available selection area. (i.e. type 1060 to filter only RT1060 boards)
Select EVK-MIMXRT1060. 
After a board is selected, a picture of the board will be displayed to help confirm the correct selection.  
5.	Click “Choose a template” to show a list of available examples in the selected repository.
The long list of examples can be filtered by typing in the available selection area. (i.e. type Hello to filter Hello World examples)
Select demo_apps/hello_world

    ![ImportRepositoryDetails](./pictures/training-getstarted-5-2-2-3-4-5.png)
 
6.	Click Browse for the “Location” field.  Choose a folder location for new projects to be created.
For this lab, use the same folder used for the SDKs (i.e. C:\users\NXP\VS-Code-Projects)
7.	Click Create.  This will add a new “Hello World” example for the i.MX RT1060 to your Projects pane.

## 5.3	Explore and Edit Project
The NXP MCUXpresso extension provides useful information for each project with a Project pane.  The developer can quickly determine the SDK type, Board, Device and SDK version for a project.  The view also provides a Components view that lists the software components available to a developer in the project.  The list uses icons to indicate if the component is used or not in the project.  Developers can add components to the project by clicking on the component.  This adds the component to the project Cmake file, so the project includes the component when being built.
1.	View Project information in NXP Project pane
Expand the different elements under the Projects pane.  
**_NOTE:_** Collapse the other panes to maximize the area for the Project information.
    * a. Repository information
    * b. MCU
    * c. Memory
    * d. Build Configurations
    * e. Components

    ![ProjectPane](./pictures/training-getstarted-5-3-a-e.png)

2.	To view the files included in a project, click on an Explorer icon ![explorer icon](./pictures/training-getstarted-explorer-icon.png).  There are two icons available to go to the Explorer perspective.  Selecting the project name in the list will display project icons.  The 2-page icon represents Explorer.  The same 2-page icon is provided at the top of the Left pane navigation. 
Click on the 2-page icon ![explorer icon](./pictures/training-getstarted-explorer-icon.png) that appears to the right of the project name.

    ![ExplorerView](./pictures/training-getstarted-5-3-2.png)

3.	The Explorer file perspective is now displayed.  The files in the Hello World project are listed in the Explorer view.
4.	The Explorer view is where you can modify the files within a project.
Click on the hello_world.c file to open the main file in the Visual Studio Code editor.

    ![Explorer Hello World](./pictures/training-getstarted-5-3-4.png)

5.	Modify the “hello world.\r\n” on line 48 to a custom message.
    ![Modify Hello World](./pictures/training-getstarted-5-3-5.png)

6.	Press Ctrl-S to save the changes to the project file.

You have now modified the default project and are ready to build the project.

## 5.4	Build Project
The build process is configured when the project is created.  The user can initiate the build from an icon in the project view.  To the right of the project name, the gear wheel icon will start the build for that project.  You need to return to the MCUXpresso extension perspective by clicking the “X” icon in the left navigation pane.  You may still be in the Explorer perspective from prior section.
1.	Click the gear wheel to the right of the hello_world project.
This will start the build process.  The OUTPUT terminal tab at the bottom of the screen displays the build progress.
2.	Alternatively, you can right click on the project name to display additional build options.
Clicking Rebuild or Clean Build will remove build artifacts from prior builds to allow the project to be  built again.  Otherwise, clicking Build Selected will result in an output of “no work to do”.
    ![BuildProject](./pictures/training-getstarted-5-4-1-2.png)

The build process should complete with an exit code of 0… Success!

## 5.5	Flash and Debug Project
MCUXpresso for Visual Studio Code allows users to program and debug projects for NXP microcontrollers.  These steps require that Debug Probe drivers are properly installed and configured.  MCUXpresso for Visual Studio Code allows the use of popular debug probes from NXP, Segger and PE Micro.  MCUXpresso Installer included the option to properly install support for the different debug probes.

The built project output binary is flashed to the target board before launching a debug session.  The Debug session provides controls and views to help the developer analyze the operation of the project.  The following steps will show how to successfully flash and program the i.MX RT1060 evaluation kit.
1.	Confirm that the on board debug probe is connected to the PC USB port.
2.	Click the Refresh arrow in the DEBUG PROBES pane to detect connected Debug Probes
    ![DebugProbes](./pictures/training-getstarted-5-5-2.png)

3.	Starting a Debug session begins by programming the target device with the built project image.

    Click the common Play triangle icon to the right of the selected project.
![DebugPlayIcon](./pictures/training-getstarted-5-5-3.png)

4.	Visual Studio Code Debug sessions provide a different “Run and Debug” perspective for the user.  This is reflected by the Bug icon in the primary left navigation pane now being highlighted.

    Key tools are labeled in the following image:

    * a.	Start Debug:  Another place to launch debug
    * b.	Debug Controls:  Pause; Step Over; Step Into; Step Over; Restart; Stop
    * c.	Variables: Locals and Registers
    * d.	Watch: Add expressions to continue to monitor
    * e.	Breakpoints: Add, Toggle and View targeted code
    * f.	Call Stack: List of active subroutines in the program
    * g.	Status Ribbon: Bottom of screen changes Orange

    ![DebugPerspective](./pictures/training-getstarted-5-5-4-a-g.png)

5.	Visual Studio Code integrates a serial console to view project debug messages.

    Click the “Serial Monitor” tab at the bottom of the screen. 
6.	Select the “MCU-Link VCom Port” under port options.  Make sure Baud rate = 115200.
7.	Click “Start Monitoring“

    ![SerialMonitor](./pictures/training-getstarted-5-5-5-7.png)

## 5.6	Setting Breakpoints
1.	Add a Breakpoint to code.  Use Call Stack to navigate to subroutine of interest.  In this case main().

    Click main() under the Call Stack pane.  
    **_NOTE:_** You may need to pause the program if your call stack indicates it is running.

2.	The editor will open the hello_world.c file where main() is located.
Click to the left of line 52.  A red icon will appear and an entry is added to Breakpoints pane.
3.	Use Debug Controls to Continue/Step through code
4.	The Hello_World program is looping while waiting to receive characters from the serial port.

    Type characters in the Serial Monitor where it indicates “Type in a message to send to the serial port”.

    Press Enter.  

    The sent character triggers the active Breakpoint.  The session is paused at the breakpoint.

    The Variables pane updates to show the sent character was captured by the device.
 ![Breakpoints](./pictures/training-getstarted-5-6-1-4.png)

5.	Some developers may want to observe this behavior at an assembly code level.  Visual Studio Code makes it easy to add an assembly view to debug.

    Right Click main() when hovering over it in the Call Stack pane.

    Select “Open Disassembly View”.
    ![Disassembly View](./pictures/training-getstarted-5-6-5.png)

    Developers can leave both windows open side-by-side to and use the Debug controls to evaluate the step-by-step execution of the program.

This completes this section of the lab.  You have imported and experimented with your first project within MCUXpresso for Visual Studio Code.
