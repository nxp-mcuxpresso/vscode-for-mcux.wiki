# <center> MCUXpresso for Visual Studio Code </center>
# <center> Getting Started with Zephyr & i.MX RT1060 </center>
### <center> June 29, 2023 </center>

# Objectives
In this lab, you will learn to install/import the tools below.  This guide is written for Windows10 to replicate the laptop images used for hands-on trainings.  But Linux or MacOS can also be used following similar steps.  
-	Visual Studio Code
-	MCUXpresso Extension for VS Code
-	Zephyr SDK 
-	Dependencies for Zephyr development
-	Zephyr Repository in VS Code


#   0   Installation Lab
##  0.1  Install VS Code and Zephyr dependencies
1.   To install Visual Studio Code (VS Code), download the installer for Windows here: https://code.visualstudio.com/download	
    
2.   For all the labs, we need to install Zephyr Developer to support CMake, Python, GCC, and other Zephyr dependencies. We also need to install the LinkServer software pack for NXP LinkServer debug probe. To install the Zephyr Developer and LinkServer, download the latest MCUXpresso Installer.  Refer to the Restricted Beta page for the latest installer link.  At the time of this guide, the latest is v2023.03 (b0.3.57) here: https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller_0.3.57.exe

Once the download is complete, run the installer and install the highlighted software kits and components. The status bar at the bottom displays the status of the installation. 

![Installer for Zephyr](./pictures/training-zephyr-0-1-2.png)

##  0.2 Install Zephyr SDK
This Zephyr SDK is a package of multiple toolchains used to build Zephyr applications.  When starting development, it is recommended to start with the latest release.  The beta release of the MCUXpresso Installer may not install the latest Zephyr SDK, but future releases of the Installer will.

1.	Confirm the latest at Zephyr SDK release.  At the time this guide was written, the latest is v0.16.0 (ignore Beta releases).  

2.	Confirm the release installed by the MCUXpresso Installer.  The version is found in the path.  In Windows, the Installer will extract this SDK to your User folder.  For example, the NXP training laptops have the username “NXP”, so the full path to the Zephyr SDK is C:\Users\NXP\zephyr-sdk-0.16.0.  If installed elsewhere, the MCUXpresso Installer will show the path in the progress output window.

3.	If the installed SDK is not the latest, download the latest from Zephyr SDK releases.  For example, the download for Windows SDK for v0.16.0 is at https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.0/zephyr-sdk-0.16.0_windows-x86_64.7z .

4.	Extract the package into the Windows User folder.  For example, the extracted path would be C:\Users\NXP\zephyr-sdk-0.16.0.  VS Code searches your User folder to find the installed Zephyr SDKs.

5.	If an older Zephyr SDK release was installed in your Users folder, feel free to delete it now.

##  0.3   Install MCUXpresso extension and Import software repository
    
1.	Download the MCUXpresso extension for VS Code.  Refer to the Restricted Beta page for the latest installer link.  At the time of this guide, the latest is v2023.03 (b0.5.60) here: https://www.nxp.com/lgfiles/updates/mcuxpresso/mcuxpresso-0.5.60.vsix

    Click the Extensions view (Ctrl+Shift+X) in VS Code. Click on the ellipsis icon at the top right corner of the menu and select Install from VSIX.  

    Browse the location of the downloaded file and select the .vsix file to begin the installation. 

    ![Install Extension](./pictures/training-zephyr-0-3-1.png)

    The MCUXpresso extension will be added to the Installed list after successful installation.
 
2.	To import the Zephyr repository, open the MCUXpresso view in VS Code and click Import Repository. 

    ![Import Repository](./pictures/training-zephyr-0-3-2.png)

3.	Confirm the latest Zephyr release.  It is recommended to start development from a Zephyr release Git tag.  By default, installing from the main branch will checkout the latest commit to the Zephyr repo, which has not been through the same level of testing and quality checks as a Zephyr release.  Note that the current Repository Importer defaults to the Main branch, but future releases of the VS Code extension will default to the latest release.  The latest release can be found at Zephyr Releases.  At the time of this guide, the latest release was v3.3.0.  

4.	Select the folder location C:\Users\.....\zephyrproject and Zephyr Repository.  For revision, type the tag for the latest release, for example v3.3.0.  Note that future releases of the VS Code extension will have a pull-down menu to select a Zephyr release.  When finished, click Import. The repository should be added to the Installed Repository view once the import is successful.

    ![Import Zephyr Repository](./pictures/training-zephyr-0-3-4.png)

    > **Note** This import step takes a long time to clone the Zephyr repo, and dependency repos (currently 53!).  VS Code shows a pop-up with the status of the West tool as it clones all the repos. 

5.	Optionally, the MCUXpresso SDK repository can be imported the same way.  This is not required when working with Zephyr.  Select the folder location 

    **C:\Users\.....\mcux-sdk.**

    ![Import MCUX Repository](./pictures/training-zephyr-0-3-5a.png)

    The repositories are successfully added to the Installed Repository view once the import is successful.

    ![Installed Repositories](./pictures/training-zephyr-0-3-5b.png)

6.	To import any example application from the Zephyr Repository, click Import example from Repository in the Projects view. The Zephyr SDK installed is selected automatically as the default SDK (if no other SDK version is located in the same path).

    ![Import Zephyr Example](./pictures/training-zephyr-0-3-6.png)

7.	To make sure the installation is done right, follow the steps in the Zephyr_VS_Code_hello_world_Lab guide to run the hello_world example from the Zephyr repo for the RT1060 EVKB.

#   1   Hello_World Lab
After successfully installing Zephyr and setting up the VS Code extension for MCUXpresso, let’s go through the detailed steps to run the Zephyr hello_world application on the RT1060 EVKB. This lab includes steps to import the hello_world example from the Zephyr repository. It also includes the steps to build, clean, debug and run the application in VS Code. 

##  1.1 Revert lab workspace

1. Close all open tabs in the Editor.  Right-Click on a tab, and select Close All.

    Use Git to revert any changes made to the Zephyr repository (repo).  These steps show a command-line option to reset the repo.  This could be done using the Source Control view in VS Code, but it can be very slow waiting for VS Code to index all the Git repos in the workspace.

2. Open the **Terminal view** in VS Code.  If it is not visible in the workspace, use the menu **View->Terminal**.

    ![View Terminal](./pictures/training-zephyr-1-1-2.png)

3. The Terminal provides a Powershell prompt, and should start in the directory of your active project.   

    ![View Terminal](./pictures/training-zephyr-1-1-3.png)

4. For these Git commands, you should change directories to the Zephyr repo directory, like C:\Users\NXP\zephyrproject\zephyr .  You can use the commands cd .. as needed to back up to the zephyr folder:

    ![View Terminal](./pictures/training-zephyr-1-1-4.png)

5. The git status command will list any files that have changed locally since the last commit in the Git repo.

    ![View Terminal](./pictures/training-zephyr-1-1-5.png) 

6. This Git command will clean any untracked files and delete them.  We are excluding the __repo__ directory links here, because these are created by the VS Code extension when the projects are imported.

    git clean -df -e __repo__

    ![View Terminal](./pictures/training-zephyr-1-1-6.png)

7. For files tracked in the repo, we will revert them with this command:

    git reset --hard 

     ![View Terminal](./pictures/training-zephyr-1-1-7.png)

 8. Click the MCUXpresso view on the left toolbar.  Find any open projects, the example shown here is the button.  Right-Click on the project, and select Project > Remove Project from Workspace.

     ![View Terminal](./pictures/training-zephyr-1-1-8.png)

Now the workspace has been reset to its starting point.  We can begin the lab in the next section.

##  1.2 Import hello_world sample 
1.	To import the hello_world application from the Zephyr Repository, click **Import example from Repository** in the Projects view.

    ![View Terminal](./pictures/training-zephyr-1-2-1.png)

2.	Select the following board settings to import the example:
-	For selecting the board, type **RT1060** to find the board **arm/mimxrt1060_evkb**. 
Make sure that the board ends with ‘B’ for the EVK**B**.
-   For selecting the example, type **hello** to find the application **samples/hello_world**
-   For application type, select **Repository Application**.
-   Click **Create** and the example should be added to the Projects view.

    ![View Terminal](./pictures/training-zephyr-1-2-2.png)

##  1.3 Build the application
The hello_world project needs to build the application image. After the code builds without any errors, the application can be run on the EVK board. 
1.	In the MCUXpresso view, right-click the project and select **Clean selected** (in case the project was previously built on an NXP laptop). 

    ![View Terminal](./pictures/training-zephyr-1-3-1.png)

    The output window during the Clean shows progress, and after the Clean shows the Build files:

    ![View Terminal](./pictures/training-zephyr-1-3-1b.png)

2.	Build the project by clicking the **Build Selected** Gear icon. 

     ![View Terminal](./pictures/training-zephyr-1-3-2a.png)

     After the build, the debug console window displays the memory usage (or compiler errors if any). 

    ![View Terminal](./pictures/training-zephyr-1-3-2b.png)

##  1.4 Connect Serial Monitor to the board
To use the Serial Monitor integrated into VS Code, connect the micro-USB cable to J1 to power the EVK. 
The onboard debugger provides a USB-UART bridge to interface with the Serial monitor.

1.	Connect the Serial monitor to the EVK’s **COM port** and select the **Baud rate**. The screenshots show the EVK enumerates as COM17, but the COM port number may be different for you.  To capture the data sent over UART, click **Start Monitoring**. 

    It can be disconnected by clicking **Stop Monitoring** after debug.

     ![View Terminal](./pictures/training-zephyr-1-4-1.png)

2.	If the serial monitor view is disabled, right-click on the panel and select the Serial Monitor option.

     ![View Terminal](./pictures/training-zephyr-1-4-2.png)

3.	Optional settings for the Serial Monitor: 
    1.	To add a monitor for another COM port select **Open an additional monitor**.
    2.	Click the icon to clear the output terminal. 
    3.	Click the **gear** icon for additional settings (data bits, stop bits, parity, DTR, RTS). 
    4.	To send a message to the serial terminal, type the command in the text box.

     ![View Terminal](./pictures/training-zephyr-1-4-3.png)

##  1.5 Debug the application
Before debugging the application, the device name should be added to the debugger launch file.  And the GDB timeout needs to be extended for some PCs.  

> **Note** This step will not be required in future versions of the MCUXpresso Extension of VS Code.

To update the launch file, switch to the **Explorer view** (Ctrl+Shift+E) and open the file

**hello_world > .vscode > launch.json**

Make changes to the configuration by adding these values to the variables: 
```json
"mcuxDevice":MIMXRT1062xxxxA:MIMXRT1060-EVKB
"mcuxLinkServerCore": cm7
```
Add this line, and save the file (Ctrl+S):
```json
"setupCommands": [{"text":"set remotetimeout 60000"}],
```

![View Terminal](./pictures/training-zephyr-1-5-0.png)

1.	Click the play icon to **Debug** the application:

     ![View Terminal](./pictures/training-zephyr-1-5-1.png)

2.	If the target selection pops up at the top of the window, select the generated **zephyr_final, zephyr.elf** file to download and debug.

     ![View Terminal](./pictures/training-zephyr-1-5-2.png)

3.	In the Serial Monitor view, the application prints the boot banner during the startup code before reaching main().

     ![View Terminal](./pictures/training-zephyr-1-5-3.png)

4.	The execution will pause at the default breakpoint at main(). 
To continue execution click **Continue** on the debug options.

     ![View Terminal](./pictures/training-zephyr-1-5-4.png)

5.	In the Serial monitor view, the application prints hello world.

     ![View Terminal](./pictures/training-zephyr-1-5-5.png)

6.	 Click **Stop** to end the debug session.

     ![View Terminal](./pictures/training-zephyr-1-5-6.png)

---

#   2 Kconfig Lab
The software used to build Zephyr applications can be configured at build time to adapt for specific application and platform needs. Configuration is handled through Kernel Config (Kconfig), which is the same configuration system used by the Linux kernel. The goal is to support configuration without having to change any source code.

Configuration options (often called symbols) are defined in Kconfig files, which also specify dependencies between symbols that determine what configurations are valid.  Kconfig definitions and settings come from many sources in the Zephyr tree, including:
- Application-specifc Kconfigs, like [samples/basic/blinky/prj.conf](https://github.com/zephyrproject-rtos/zephyr/blob/main/samples/basic/blinky/prj.conf)
-	board-specific Kconfigs, like [boards/arm/mimxrt1060_evk/mimxrt1060_evkb_defconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/boards/arm/mimxrt1060_evk/mimxrt1060_evkb_defconfig)
-	SOC-specific Kconfigs, like [soc/arm/nxp_imx/rt/Kconfig.soc](https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/arm/nxp_imx/rt/Kconfig.soc)
-	SOC family Kconfigs, like [soc/arm/nxp_imx/rt/Kconfig.defconfig.series](https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/arm/nxp_imx/rt/Kconfig.defconfig.series)
-	Kernel Kconfigs, like [kernel/Kconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/kernel/Kconfig)
-	Driver Kconfigs, like [drivers/gpio/Kconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/drivers/gpio/Kconfig)
-	Subsystem Kconfigs, like [subsys/console/Kconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/subsys/console/Kconfig)
-	Kconfigs for other open-source modules, like [modules/mbedtls/Kconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/modules/mbedtls/Kconfig)

The outputs from Kconfig are build-time generated files for the application.  One text file .config is the final merged Kconfig symbols from all Kconfig sources used by the application.  Another file autoconf.h is a C header file with macros that can be tested at build time.  These lab steps will demonstrate how these files are useful, to confirm the Kconfig settings used during the most recent build of the application.

Kconfigs can be defined as different types.  In this lab, we will explore 3 different types: boolean, integer, and choice Kconfigs.  The lab steps will modify the following Kconfigs, and demonstrate how they configure the application:
-	CONFIG_CONSOLE : (type boolean) selects if Zephyr’s Console subsystem is included in the application
-	CONFIG_COMPILER_OPTIMIZATIONS : (type choice) selects which compiler optimization setting is used when the application is built
-	CONFIG_MAIN_STACK_SIZE : (type integer) sets the stack size in bytes for the Main thread

For Zephyr application development, typical Kconfig options are set at the application level.  This lab will give some simple examples to get familiar with how Kconfigs are modified for applications.  These lab sections include modifying the prj.conf file, which is the Kconfig file at the application level.  And also create a new board-specific Kconfig file, which configures the app when it is built for a specific board.

##  2.1 Changing a Kconfig symbol for an application
First we will import a Zephyr sample application into VS Code, build it, explore the existing Kconfig symbols, and make a simple Kconfig change.  This section uses the blinky application, and will modify the application Kconfig in [prj.conf](https://github.com/zephyrproject-rtos/zephyr/blob/main/samples/basic/blinky/prj.conf).
1.	Open VS Code.  In the Quickstart Panel, click **Import Example from Repository**.  If needed, the steps to import an example, build, and debug it are included in ***Zephyr_VS_Code_hello_world_Lab.pdf***.

    ![Import Zephyr Example](./pictures/training-zephyr-2-1-1.png)
2.	Import the blinky sample with the following settings:
    -	For the board, you can type **RT1060** to filter the board **arm/mimxrt1060_evkb**. Be sure this is the board with ‘B’ on the end of the EVK**B** name, otherwise the LED will not blink on your board.
    -	For the example template, type **blinky** to filter the app **samples/basic/blinky**
    -	For Application type, select **Repository Application**
    -	Click **Create**

        ![Import Blinky Example](./pictures/training-zephyr-2-1-2.png)

3.	Clean the blinky project.  Note that we are cleaning this project in case this project was built previously (like on an NXP laptop already used for this lab).  Cleaning will force a full rebuild.  To clean the project, click the MCUXpresso view on the left toolbar, right-click the blinky project, and select **Clean Selected**.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-3a.png)

    The Output tab will print the progress during the clean and rebuild, and show the Clean finishes when the Build files are written.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-3b.png)

4.	Build the blinky project

    ![Import Blinky Example](./pictures/training-zephyr-2-1-4.png)

5.	If not already connected to the board, connect the micro-USB cable to J1, to power and debug the EVK.  In VS Code, connect the Serial Monitor to the EVK’s COM port, and click **Start Monitoring**.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-5.png)

6.	When the build completes, take note of the memory sizes.  We will refer back to this memory usage in the later steps in this lab.  In VS Code, this is found in the Output view after the build completes.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-6.png)

7.	Fix the device name in the debugger launch file.  Switch to the **Explorer view**, under the blinky project, open the file **.vscode->launch.json**.  This step will not be needed in later versions of the MCUXpresso extension.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-7.png)

8.	Make the highlighted changes below: copying the mcuxDevice and mcuxLinkServerCore settings, and adding the setupCommands line.  Save the file (Ctrl-S).

    ```json
    {
      "configurations": [
        {
          "type": "cppdbg",
          "name": "Debug project configuration",
          "request": "launch",
          "cwd": "${workspaceRoot}",
          "MIMode": "gdb",
          "program": "",
          "setupCommands": [{"text":"set remotetimeout 60000"}],
          "variables": {
            "mcuxStopAtSymbol": "main",
            "mcuxDevice": "MIMXRT1062xxxxA:MIMXRT1060-EVKB",
            "mcuxLinkServerCore": "cm7",
            "mcuxSerialNumber": "0229000009b3ca5e00000000000000000000000097969905",
            "mcuxAttach": "false",
            "mcuxPort": "",
            "mcuxSwoPort": "",
            "mcuxTelnetPort": "",
            "mcuxSeggerRTOSPlugin": "",
            "mcuxSeggerScript": ""
          },
          "logging": {
            "engineLogging": false
          }
        }
      ]
    }
    ```
9.	Debug the blinky project.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-9.png)

10.	If this target selection pops-up at the top of the window, select the generated **zephyr_final, zephyr.elf file** to download and debug:

    ![Import Blinky Example](./pictures/training-zephyr-2-1-10.png)

11.	In the Serial Monitor view, you will see the app prints the boot banner during the startup code, before main() is reached:

    Blinky boot banner in Serial Monitor:
    ```
    *** Booting Zephyr OS build zephyr-v3.3.0 ***
    ```
12.	Continue executing the application.  The green LED near the center of the EVK board should be blinking.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-12.png)

13.	Stop the debugger

    ![Import Blinky Example](./pictures/training-zephyr-2-1-13.png)

Now that we have the default blinky sample working, we will explore some Kconfig settings, and make some simple changes.

14.	In the Explorer view, find the **build folder** under the blinky project.  This is a generated folder created when building the blinky project.  Every Zephyr application has a build folder after it is built.  It contains all the generated files from the build tools, like the object code from the compiler, and the linker outputs.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-14.png)

15.	In the build folder, open the file **zephyr/.config**.  

    ![Import Blinky Example](./pictures/training-zephyr-2-1-15.png)

The .config file is the final merged Kconfig settings for the application, generated when the application is built.  It is a helpful resource to use to confirm the Kconfig settings used by the application.  The Kconfig settings can come from many different source files during the build.  They can also have dependencies on other Kconfigs.  Sometimes a Kconfig setting can be confusing when reviewing the sources.  Verifying the Kconfig in the .config file confirms the setting used during the build.  And these lab steps demonstrate, after making Kconfig changes, it is helpful to review the generated .config file to confirm those changes were used during the build.

Another good tip is to review the .config file to optimize you application.  You may find there are features/drivers/subsystems enabled that you do not need in your application, and you can make changes to remove them.  Or the .config file may reveal settings that are not ideal for your application, and you can change them.

Because the .config file is generated during the build, it is important to understand what happens when changing this file.  Any modifications to this file can be reverted if the .config file is re-generated again during a build.  For Kconfig changes to be retained, it is best to make the change in a Kconfig source file.  In this lab section, we will demonstrate modifying the application’s prj.conf file, and then confirming the modification in the .config file.

16.	In the .config file, search for the symbol **CONFIG_CONSOLE**.  This is a boolean Kconfig, and shows as “=y”.  Booleans use `y` for Yes and `n` for No.  Here “=y” means the symbol is selected, or enabled.  Symbols that are not selected (or disabled) are commented out.  In this .config file, we see that CONFIG_CONSOLE is selected by default in the blinky sample, and CONFIG_LORA is not selected.

    ```c 
    #
    # Device Drivers
    #
    # CONFIG_LORA is not set
    CONFIG_CONSOLE=y
    ```

17.	In the Explorer view, open the **prj.conf** file under the blinky project.

    ![Import Blinky Example](./pictures/training-zephyr-2-1-17.png)

18.	Modify the prj.conf file, by copying the line highlighted below.  This will disable the Console subsystem, and it will be removed from the application.  Save the prj.conf file (Ctrl-S)

    ```c
    CONFIG_GPIO=y
    CONFIG_CONSOLE=n
    ```

    Notice after saving this file, the build tools are run immediately.  It does not build the application image or run the C compiler.  But it does run the Kconfig tools, and re-generates the .config file with this change.

19.	Go back to the **.config** file already open in the editor.  Notice that CONFIG_CONSOLE is no longer set in this generated file.
    ```c
    # CONFIG_CONSOLE is not set
    ```

20.	**Rebuild the blinky application**.  When the build finishes, the memory usage in the Output view shows a slight reduction in the flash size, since the Console subsystem has been removed from the application.

    ### CONFIG_CONSOLE = y	
    | Memory region |   Used Size |  %age Used 
    |:--------------|------------:|-----------:
    |FLASH:         |     28706 B |    0.34% 
    |RAM:           |        4 KB |    0.01% 

    ### CONFIG_CONSOLE = n
    | Memory region |   Used Size |  %age Used 
    |:--------------|------------:|-----------:
    |FLASH:         |  28586 B    |    0.34%   
    |RAM:           |  4 KB       |    0.01%   

21.	If you debug the blinky application now with the Serial Monitor connected, you will find the app no longer prints the boot banner with the Console removed.  You can see the application still executes correctly with the LED blinking.

##  2.2 guiconfig tool to explore Kconfig symbols 
In this section, we will introduce a tool integrated with Zephyr called guiconfig.  This is an interactive tool to explore and configure Kconfig symbols.  Guiconfig can be helpful to search for Kconfig symbols, see the different options, understand the dependencies with other symbols, and find where the symbols are located in the source files.  

Zephyr offers two similar tools for this, the other is called menuconfig.  The difference is menuconfig is text-based for CLI, while guiconfig opens a new window and works with the mouse.  Both menuconfig and guiconfig are opened using command line.  With this VS Code extension, guiconfig works best, and will be shown in this lab.
1.	In VS Code, return to the **.config file** already opened in the editor.
2.	Search for the word **OPTIMIZATIONS**.  You will find these symbols:
    ```c
    CONFIG_SIZE_OPTIMIZATIONS=y
    # CONFIG_SPEED_OPTIMIZATIONS is not set
    # CONFIG_DEBUG_OPTIMIZATIONS is not set
    # CONFIG_NO_OPTIMIZATIONS is not set
    ```

These Kconfig symbols are for the compiler optimizations.  When debugging an application and stepping through code, it is helpful to disable optimizations.  You can see Zephyr offers an optimization setting for debugging.  But we prefer to disable all optimizations when single-stepping or setting breakpoints.    

But how does one find that these Kconfigs exist, or how to use them?  One option we will use for this is guiconfig.

3.	Find the **Terminal view** at the bottom.  This view defaults to a Powershell command prompt.

4.	If needed, change to the directory of the blinky sample, in our blinky application folder.  On NXP training laptops, that command with full path is:

    **cd c:\Users\NXP\zephyrproject\zephyr\samples\basic\blinky**

    ![Import Blinky Example](./pictures/training-zephyr-2-2-4.png)     

5.	Copy this command below to the Terminal.  This may take several seconds, but then a new window should open.  This is the build command for CLI to build this application for the RT1060 EVKB.  But we are adding “-t guiconfig” to open the tool.
    ``` 
    west build -t guiconfig -b mimxrt1060_evkb .\
    ```

    ![Import Blinky Example](./pictures/training-zephyr-2-2-5.png)

6.	Check the **“Show name” box**.  This adds a column on the right with the name of the Kconfig symbols.

    ![Import Blinky Example](./pictures/training-zephyr-2-2-6.png)

7.	To search for a Kconfig symbol, click the **Jump to button**.

    ![Import Blinky Example](./pictures/training-zephyr-2-2-7.png)

8.	Search for the word **OPTIMIZATIONS**.  The results below are found.  

    ![Import Blinky Example](./pictures/training-zephyr-2-2-8.png)

9.	To see a more intuitive view, **double-click on the “optimize for size”** result.  

    ![Import Blinky Example](./pictures/training-zephyr-2-2-9.png)

Guiconfig helps illustrate that Kconfigs are like a hierarchical menu.  You can use guiconfig (or menuconfig) to browse through the menu to find all the Kconfig settings, and make changes.  We also see here the OPTIMIZATIONS setting is a choice Kconfig.  Guiconfig uses a radio button for this choice, to pick 1 of the 4 options.  The text in the lower window shows details about each symbol, like a description, and the source where this Kconfig is defined.

10.	Click the setting **“Optimize nothing”** to disable compiler optimizations, then click the **Save button**, and close the guiconfig window. 

    ![Import Blinky Example](./pictures/training-zephyr-2-2-10.png)

11.	Back in VS Code, return to the **.config** file already open in the editor.  Notice guiconfig made changes to the OPTIMIZATIONS settings.  We saw in guiconfig, this OPTIMIZATIONS Kconfig is a choice of 4 options.  But to select a choice, we select the boolean CONFIG_NO_OPTIMIZATIONS=y, which also deselected CONFIG_SIZE_OPTIMIZATIONS.
    ```c  
    # CONFIG_SIZE_OPTIMIZATIONS is not set
    # CONFIG_SPEED_OPTIMIZATIONS is not set
    # CONFIG_DEBUG_OPTIMIZATIONS is not set
    CONFIG_NO_OPTIMIZATIONS=y
    ```

Guiconfig made this change in the .config file.  But remember, this is a generated file, and will not retain this change if it is rebuilt.  We could build the app with this change right now, and see the change’s effect on the app.  But to make this change permanent, we should add this Kconfig selection to our app’s prj.conf file.

12.	Return to the **prj.conf** file already open in the editor.  Add the highlighted line below, and save the file.  
    ```
    CONFIG_GPIO=y
    CONFIG_CONSOLE=n
    CONFIG_NO_OPTIMIZATIONS=y
    ```

13.	In the MCUXpresso view, rebuild the blinky application.  At the end of the build, the memory usage shows a large increase in flash usage after optimizations are disabled.  But this change can also make the app much easier to debug.

    ### CONFIG_SIZE_OPTIMIZATIONS=y	
    |Memory region  |  Used Size |  %age Used
    |---------------|-----------:|-----------:
    |FLASH:         |  28706 B   |     0.34%
    |RAM:           |  4 KB      |     0.01%	

    ### CONFIG_NO_OPTIMIZATIONS=y
    |Memory region  |  Used Size |  %age Used
    |---------------|-----------:|-----------:
    |FLASH:         |  54814 B   |     0.65%
    |RAM:           |  4160 B    |     0.01%

##  2.3 Board-specific Kconfigs for an application
The previous sections set application Kconfigs using the app’s prj.conf file.  Kconfigs in the prj.conf apply across any hardware platform that app is built on.  Another option is to create a board-specific Kconfig file for the application.  This is useful when you want the same application to build on multiple boards, and may want different Kconfigs depending on the hardware.  This method is frequently used by the sample applications in the Zephyr repository, like [samples/net/zperf/boards/mimxrt1060_evk.conf](https://github.com/zephyrproject-rtos/zephyr/blob/main/samples/net/zperf/boards/mimxrt1060_evk.conf).  This lab section will give an example of setting board-specific Kconfigs for an app.

In the last section, the lab steps disabled compiler optimizations to ease debugging.  A common consequence of disabling optimizations for an application is that a stack size may need to increase to enable the larger RAM requirement.  These steps will first intentionally overflow the existing stack size for the Main thread, and then increase the Main thread stack size using CONFIG_MAIN_STACK_SIZE.  Other stack size settings frequently used in Zephyr applications include:
-	CONFIG_IDLE_STACK_SIZE
-	CONFIG_ISR_STACK_SIZE
-	Plus each thread has an individual stack size

For the first steps, we will confirm the current CONFIG_MAIN_STACK_SIZE.  And then intentionally overflow this stack size.
1.	In VS Code, return to the **.config file** already open in the editor.  Search for **CONFIG_MAIN_STACK_SIZE**, and take note of the current size.  This is an example of an integer Kconfig, setting the size in bytes:
    ```
    CONFIG_MAIN_STACK_SIZE=1024
    ```

2.	In the Explorer view, **open main.c**, in the src folder.

    ![Import Blinky Example](./pictures/training-zephyr-2-3-2.png)

3.	To overflow the Main thread stack, copy the highlighted lines of code below, and add to the beginning of main() in main.c.  To overflow the stack, we are declaring an array that is size 1+CONFIG_MAIN_STACK_SIZE.  Save main.c (Ctrl-S).

    ```c
    void main(void)
    {
            int ret;
            /* Add an array that is too large for the Main thread stack */
            uint8_t large_buf[1025] = {0};
            if(large_buf[0] != 0)    /* to force compiler to keep large array */
                    while(1);

            if (!gpio_is_ready_dt(&led)) {
                    return;
            }
    ```

4.	Optional, if you build and debug the application now, you will find the app builds, but it no longer blinks the LED, and instead ends up in a fault when the stack overflows.

The next steps will increase the size of CONFIG_MAIN_STACK_SIZE, using a board-specific Kconfig file.

5.	In the Explorer view, right-click the blinky project folder, and **select New Folder**.

    ![Import Blinky Example](./pictures/training-zephyr-2-3-5.png)

6.	Name the new folder **boards**.  Note, if this boards sub-directory already exists (from someone doing this lab previously), skip this step.

    ![Import Blinky Example](./pictures/training-zephyr-2-3-6.png)

7.	Right-click the boards folder, and **select New File**.
8.	The new file must be named after the board we are building for: **mimxrt1060_evkb.conf**.

    ![Import Blinky Example](./pictures/training-zephyr-2-3-8.png)

9.	**Copy the line below**, and add to the new file.  Save mimxrt1060_evkb.conf (Ctrl-S).

    ```c
    CONFIG_MAIN_STACK_SIZE=2048
    ```
10.	Clean the project.  Note that asking VS Code to build the project right now will not work.  The build system will not detect that a new Kconfig file was added to the application, so it will think nothing has changed since the last build.  To force the build system to include the new file, go to the MCUXpresso view, right-click the blinky project, and **select Clean Selected**.

    ![Import Blinky Example](./pictures/training-zephyr-2-3-10.png)

11.	Cleaning the project also processed all the Kconfigs, and re-generated the .config file.  If you return to .config already open in the Editor, CONFIG_MAIN_STACK_SIZE has been updated to 2048.
12.	Debug the blinky project, and run on the board.  The LED blinks again, now with the larger Main thread stack size.

##  2.4 Clean up after lab
This Kconfig lab is completed.  But the following steps will clean up the VS Code workspace:
1.	Stop the Debugger

    ![Import Blinky Example](./pictures/training-zephyr-2-4-1.png)

2.	Close all Editor tabs.  Right-Click on a tab, and select **Close All**.
3.	If this is the last lab and you are done using the board, you should disconnect the Serial Monitor.  Find the Serial Monitor view, and click **Stop Monitoring**.

    ![Import Blinky Example](./pictures/training-zephyr-2-4-3.png)

4.	If you are done with this NXP laptop, or want to revert the workspace, see the first section “Revert lab workspace” in the lab guide Zephyr_VS_Code_hello_world_lab.  These steps cover deleting projects from the VS Code workspace, and reverting the Zephyr Git repo.

### Additional Resources
-	[Zephyr Kconfig documentation](https://docs.zephyrproject.org/latest/build/kconfig/index.html)
-	[guiconfig and menuconfig interactive Kconfig tools](https://docs.zephyrproject.org/latest/build/kconfig/menuconfig.html)
-	[Sources of Kconfig symbols, and how they are merged](https://docs.zephyrproject.org/latest/build/kconfig/setting.html#the-initial-configuration)
-   Webinar with more Kconfig training: [Application Portability Made Easy With Zephyr OS and NXP](https://www.nxp.com/design/training/application-portability-made-easy-with-zephyr-os-and-nxp:TIP-APPLICATION-PORTABILITY-MADE-EASY-WITH-ZEPHYR)

#   3   Debug Lab
In this lab, we will go through detailed steps to run the Synchronization application on the RT1060 EVKB. The Debug lab includes steps to build/debug the application and details on debug tools/controls in VS Code. It also includes steps to enable thread awareness by setting up Kconfig symbols for the application example. We will take a closer look at key features like Thread status, Stack usage, Call Stack, Thread structure, and more.

## 3.1  Import Synchronization application example 
Follow the steps to import the example, similar to the steps in the ***Zephyr_VS_Code_hello_world_lab guide***.
1.	To import the synchronization application from the Zephyr Repository, click **Import example from Repository** in the Quickstart Panel.  

    ![Import Example](./pictures/training-zephyr-3-1-1.png)

2.	Select the following board settings to import the example:

    -	For selecting the board, type **RT1060** to find the board **arm/mimxrt1060_evkb**. 
    Make sure that the board ends with ‘B’ for the EVK**B**.
    -	For selecting the example, type **synchronization** to find the application **samples/synchronization**
    -	For application type, select **Repository Application**.
    -	Click **Create** and the example should be added to the Projects view.

        ![Synchronization Zephyr](./pictures/training-zephyr-3-1-2.png)
 
##  3.2 Enable thread awareness and build the example
1.	To enable thread awareness for debugging, we need to add specific Kconfig symbols to the application example. Repeat the steps in the ***Zephyr_VS_Code_Kconfig_lab guide*** to modify the prj.conf file and verify the generated .config file. 

    Add the following Kconfig symbols to the **prj.conf** file and save the file (Ctrl+S):
    ```c
    CONFIG_DEBUG_THREAD_INFO=y
    CONFIG_INIT_STACKS=y
    CONFIG_THREAD_STACK_INFO=y
    ```
 
     ![CONFIG Values](./pictures/training-zephyr-3-2-1.png)

2.	In the MCUXpresso view, right-click the project and select **Clean selected** (in case the project was previously built on an NXP laptop). 

    ![Clean Project](./pictures/training-zephyr-3-2-2.png)

    The output window during the Clean shows progress, and after the Clean shows the Build files:

    ![Clean Output](./pictures/training-zephyr-3-2-2b.png)

3.	Build the project by clicking the **Build Selected** Gear icon. 

    ![Build Selected](./pictures/training-zephyr-3-2-3a.png)

    After the build, the debug console window displays the memory usage (or compiler errors if any). 

    ![Build Output Results](./pictures/training-zephyr-3-2-3b.png)

4.	Before debugging the application, the device name should be added to the debugger launch file.  And the GDB timeout needs to be extended for some PCs.  

    > **Note** This step will not be required in future versions of the MCUXpresso Extension of VS Code. 

    To update the launch file, switch to the **Explorer view** (Ctrl+Shift+E) and open the file

    **synchronization > .vscode > launch.json**

    Make changes to the configuration by adding these values to the variables:     
    ```json
    "mcuxDevice":MIMXRT1062xxxxA:MIMXRT1060-EVKB
    "mcuxLinkServerCore": cm7
    ```
    Add this line, and save the file (Ctrl+S):
    ```json
    "setupCommands": [{"text":"set remotetimeout 60000"}],
     ```
    ![Explorer Launch.Json](./pictures/training-zephyr-3-2-4.png)

5.	To enable the Peripheral view in VS Code for debugging, we need to add the svdPath pointing to the SVD file in the launch.json file. Please refer to the ***Zephyr_VS_Code_installation_lab*** guide and follow the steps to import the MCUXpresso SDK repository.

    Add this line to the **launch.json** file.  Note, if not using an NXP laptop, change the path to your SVD file, and save the file (Ctrl+S):

    ```json
    "svdPath": "C:/Users/NXP/mcux-sdk/svd/MIMXRT1062/MIMXRT1062.xml",
    ```

    ![SVD Path Added](./pictures/training-zephyr-3-2-5.png)

##  3.3 Exploring Debug Tools and Controls 
After building the application and enabling thread awareness, let’s explore the debug tools and controls in the Run and Debug view. 

1.	If not already connected to the board, connect the micro-USB cable to J1, to power and debug the EVK. Connect the Serial monitor to the EVK’s COM port and click **Start Monitoring**. 

    ![Serical Monitor](./pictures/training-zephyr-3-3-1.png)

2.	Click the play icon to **Debug** the Synchronization application.

    ![Debug Project](./pictures/training-zephyr-3-3-2.png)

3.	If this target selection pops up at the top of the window, select the **zephyr_final (zephyr.elf)** in the pop-up for selecting the launch target.

    ![Zephyr Target Selection](./pictures/training-zephyr-3-3-3.png)

4.	The following debug tools/controls are enabled in the Run and Debug view:
    1.	**Debug controls**: Resume/Pause, Step over, Step into, Restart, Stop
    2.	**Variables**: Locals and Registers 
    3.	**Watch**: Add expressions to monitor
    4.	**Call Stack**: List of active subroutines in the program
    5.	**Breakpoints**: Add, toggle, and view breakpoints in the code
    6.	**Status ribbon**: Ribbon color changes to orange

        ![Debug Perspective](./pictures/training-zephyr-3-3-4.png)

5.	To continue with the debug execution click **Resume**. The application prints hello world (both threads) in the Serial Monitor view.

    ![Serial Monitor Output](./pictures/training-zephyr-3-3-5.png)

##  3.4 Debugging with Thread awareness – RTOS Viewer
The synchronization application has two threads (threadA and threadB) taking turns printing a message to the console. The example uses semaphores to synchronize the two tasks. 


1.	While the debug session is active, go to the **Run and Debug** view, and open the source file with the main() subroutine in the editor.

    Add a breakpoint by double-clicking on the left side of line 48. A red dot next to the line and an entry in the Breakpoints window confirms the addition of the breakpoint. 

    ![Add Breakpoint](./pictures/training-zephyr-3-4-1.png)

2.	The debug session will halt at the helloLoop(), and the debug controls can be used to resume or step through the code. The synchronization application will print to the terminal after clicking **Resume** a couple of times.
 
     ![RTOS VIEWER 1](./pictures/training-zephyr-3-4-2a.png)

    When the debugger halts at the breakpoint, the application threads and details are displayed in the RTOS viewer window. The details include the status of each thread along with its priorities, stack pointer, and stack usage. 

    **Pause** the debug session to notice the changes in the status of each thread.
 
      ![RTOS VIEWER 2](./pictures/training-zephyr-3-4-2b.png)

3.	Along with the RTOS viewer, the **Call Stack** window provides more information about the threads in the application:
    -	Thread 1: **threadA**

         ![Thread A](./pictures/training-zephyr-3-4-3a.png)    

    -	Thread 2: **idle** 

         ![Idle Thread](./pictures/training-zephyr-3-4-3b.png)    

    -	Thread 3: **threadB**

         ![Thread B](./pictures/training-zephyr-3-4-3c.png)    

4.	The **Watch** window and the **Variables** window can be used to add local variables and CPU registers that need to be monitored.

    ![Watch and Variables](./pictures/training-zephyr-3-4-4.png)       

5.	The Peripheral View will be added to the Debug view when the debugger is connected. To search for a specific peripheral, type the name in the text box (eg. LPUART).


    ![Peripheral View](./pictures/training-zephyr-3-4-5a.png)    

    ![Peripheral View LPUART](./pictures/training-zephyr-3-4-5b.png)    

6.	To end the debug session, remove all Breakpoints and resume the application. Click **Stop** to end the debug session. Click **Stop Monitoring** to disconnect the Serial Monitor. To revert the changes made to the git repo please go through the ***Zephyr_VS_Code_hello_world_Lab guide***.


### Additional Resources
-	[VS Code Debugging](https://code.visualstudio.com/docs/editor/debugging)
-	[Embedded Tooling RTOS View](https://learn.microsoft.com/en-us/cpp/embedded/rtos-view?view=msvc-170)
-	[Embedded Tooling Peripheral View](https://learn.microsoft.com/en-us/cpp/embedded/peripheral-view?view=msvc-170)

#   4   Devicetree Lab
This lab uses the Zephyr [button sample application](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/basic/button), which reacts when a button on the board is pressed.  The following sections will make changes to the devicetree, and use the button sample to confirm these changes.  These devicetree changes include the polarity of the GPIO signal for the button, and the baud rate of the Console UART.
##  4.0 Devicetree Overview
A devicetree is a hierarchical data structure that is used to describe and configure hardware.  Like Linux, Zephyr uses devicetree to describe the hardware platform.  Unlike Linux, Zephyr’s devicetree uses very little memory, is static, and set at build-time.  
The devicetree is a hierarchy of nodes and sub-nodes.  A node typically describes a hardware component.  Nodes have properties that describe the characteristics of the node, and can be used to configure the hardware.  Below is an example of a GPIO node from the [MIMXRT1060-EVK devicetree board file](https://github.com/zephyrproject-rtos/zephyr/blob/main/boards/arm/mimxrt1060_evk/mimxrt1060_evk.dts).  This is the GPIO signal connected to the button on the board.  The node name is button-1, and has a node label user_button.  The properties of this node tie it to GPIO port5 pin0, and configure it as an active-low signal with a pull-up resistor enabled.  In this lab, we will change the property of this pin to active-high, and confirm how this changes the behavior of the button sample application.
```c
user_button: button-1 {
        gpios = <&gpio5 0 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
};
```
The button sample application code interacts with this button hardware using a devicetree alias named sw0.   An alias creates another devicetree name to reference a specific node.  For example, the MIMXRT1060-EVK devicetree board file defines the sw0 alias below, which points to the node label user_button.  Aliases are convenient for hardware abstraction, and Zephyr sample applications use aliases frequently.  For example, the button sample application runs on dozens of boards supported by Zephyr.  The requirements of this button sample to run on a board are: 1) the board must support the GPIO driver, and 2) the board’s devicetree must have an alias sw0 that points to the GPIO pin node of the button.  The board’s devicetree is then free to map the sw0 alias to any GPIO pin.
```c
aliases {
        sw0 = &user_button;
        led0 = &green_led;
};
```
Devicetrees can also include chosen nodes.  Chosen nodes are similar to aliases, because they point software to specific devicetree nodes for hardware abstraction.  For example, most Zephyr applications use Zephyr’s Console subsystem, including this button sample application.  This Console uses the chosen node “zephyr,console” to know which hardware interface should be used.  Below are some chosen node examples from the MIMXRT1060-EVK board devicetree file.  This EVK uses the lpuart1 peripheral for the Console interface.  In this lab, we will change the baud rate in the devicetree for this lpuart1 node, and confirm how the change affects the Console interface.
```c
        chosen {
                zephyr,console = &lpuart1;
                zephyr,flash = &is25wp064;
                zephyr,shell-uart = &lpuart1;
                zephyr,canbus = &flexcan2;
                zephyr,display = &lcdif;
        };
```

##  4.1 Explore with the MCUXpresso Device Tree viewer
First we will import the Zephyr button sample application into VS Code, build it, and explore the devicetree.  
1.	Open VS Code.  In the Quickstart Panel, click **Import Example from Repository**.  If needed, the steps to import an example, build, and debug it are included in ***Zephyr_VS_Code_hello_world_Lab.pdf***.

    ![Import Repository](./pictures/training-zephyr-4-1-1.png)

2.	Import the button sample with the following settings:
-	For the board, you can type **RT1060** to filter the board **arm/mimxrt1060_evkb**. Be sure this is the board with ‘B’ on the end of the EVK**B** name, otherwise the LED will not toggle on your board.
-	For the example template, type **button** to filter the app **samples/basic/button**
-	For Application type, select **Repository Application**
-	Click **Create**

    ![Import Button Example](./pictures/training-zephyr-4-1-2.png)

3.	Clean the button project.  Note that we are cleaning this project in case this project was built previously (like on an NXP laptop already used for this lab).  Cleaning will force a full rebuild.  To clean the project, click the MCUXpresso view on the left toolbar, right-click the button project, and **select Clean Selected**.

    ![Clean Selected](./pictures/training-zephyr-4-1-3.png)

    The Output tab will print the progress during the clean and rebuild, and show the Clean finishes when the Build files are written.

    ![Clean Output](./pictures/training-zephyr-4-1-3b.png)

4.	Build the button project

    ![Build Project](./pictures/training-zephyr-4-1-4.png)

5.	If not already connected to the board, connect the micro-USB cable to J1, to power and debug the EVK.  In VS Code, connect the Serial Monitor to the EVK’s COM port, and click **Start Monitoring**.

    ![Open Serial Monitor](./pictures/training-zephyr-4-1-5.png)

6.	When the build completes, the Output view shows the image executable zephyr.elf was built, and gives a summary of the memory usage.

    ![Import Button Example](./pictures/training-zephyr-4-1-6.png)

7.	Fix the device name in the debugger launch file.  Switch to the **Explorer view**, under the button project, open the file **.vscode->launch.json**.  This step will not be needed in later versions of the MCUXpresso extension.

    ![Import Button Example](./pictures/training-zephyr-4-1-7.png)

8.	Make the highlighted changes below: copying the mcuxDevice and mcuxLinkServerCore settings, and adding the setupCommands line.  Save the file (Ctrl-S).
    ```json
    {
      "configurations": [
        {
          "type": "cppdbg",
          "name": "Debug project configuration",
          "request": "launch",
          "cwd": "${workspaceRoot}",
          "MIMode": "gdb",
          "program": "",
          "setupCommands": [{"text":"set remotetimeout 60000"}],
          "variables": {
            "mcuxStopAtSymbol": "main",
            "mcuxDevice": "MIMXRT1062xxxxA:MIMXRT1060-EVKB",
            "mcuxLinkServerCore": "cm7",
            "mcuxSerialNumber": "0229000009b3ca5e00000000000000000000000097969905",
            "mcuxAttach": "false",
            "mcuxPort": "",
            "mcuxSwoPort": "",
            "mcuxTelnetPort": "",
            "mcuxSeggerRTOSPlugin": "",
            "mcuxSeggerScript": ""
          },
          "logging": {
            "engineLogging": false
          }
        }
      ]
    }
    ```
9.	Debug the button project.

    ![Debug Button](./pictures/training-zephyr-4-1-9.png)

10.	If this target selection pops-up at the top of the window, select the generated 
**zephyr_final, zephyr.elf file** to download and debug:

    ![Import Button Example](./pictures/training-zephyr-4-1-10.png)

11.	Continue executing the application.  

    ![Import Button Example](./pictures/training-zephyr-4-1-11.png)

12.	In the Serial Monitor view, you will see the app prints the following:

    Button sample output in Serial Monitor:
    ```
    *** Booting Zephyr OS build zephyr-v3.3.0 ***
    Set up button at gpio@400c0000 pin 0
    Set up LED at gpio@401b8000 pin 8
    Press the button
    ```
13.	Notice the green LED D8 is lit (near the center of the EVK, close to the RT1060 MCU).  **Press the button SW5**.  The green LED turns off when the button is pressed, and turns back on when the button is released.  The Console also prints every time the button is pressed.

    Serial Monitor output after button is pressed twice:
    ```
    *** Booting Zephyr OS build zephyr-v3.3.0 ***
    Set up button at gpio@400c0000 pin 0
    Set up LED at gpio@401b8000 pin 8
    Press the button
    Button pressed at 1563343033
    Button pressed at 1570503576
    ```
Also notice the Console prints the “Button pressed” message when the button is pressed, not when the button is released.  This is important for a devicetree change we will make in the next lab section.  The EVK schematic snippet below shows pressing the button SW5 shorts the GPIO signal to GND.  So the “Button pressed” message occurs on the falling edge of this GPIO signal.

![Button Schematic](./pictures/training-zephyr-4-1-13.png)

14.	Stop the debugger

    ![Stop Debug](./pictures/training-zephyr-4-1-14.png)

    Now that we have the default button sample working, we will explore the devicetree, the sw0 alias, and the button-1 GPIO node.

15.	Open the MCUXpresso Device Tree view in VS Code.  Click the MCUXpresso extension on the left toolbar, and find the Device Tree view.  Click the **Refresh Device Tree button**.  Notice the refresh should be done after the Zephyr application is built.  That build generates the devicetree files used by this viewer.

    ![Devicetree Refresh](./pictures/training-zephyr-4-1-15a.png)

    The viewer takes some time parsing the devicetree before displaying it:

    ![Devicetree View](./pictures/training-zephyr-4-1-15b.png)
 
16.	In the Device Tree view, expand the aliases group, and **click on the sw0 alias**.  When clicking a node or property, the MCUXpresso Device Tree viewer will open the source location of where that node is defined or a property is set.  In this case, the viewer opens the [board devicetree file mimxrt1060_evk.dts](https://github.com/zephyrproject-rtos/zephyr/blob/main/boards/arm/mimxrt1060_evk/mimxrt1060_evk.dts).  And the viewer finds the line of code where the alias sw0 is set to node label user_button.

    Because sw0 is an alias, notice in the Device Tree viewer it also shows us the full devicetree path to the aliased node.  This shows the sw0 alias points to the sub-node button-1, which is part of the node gpio_keys.  

    ![Locate Button Node](./pictures/training-zephyr-4-1-16.png)

17.	In the Device Tree viewer, expand the node gpio_keys, and **click on the button-1 node**.  The viewer finds this node in the same board devicetree file.

    ![Button Node DTS](./pictures/training-zephyr-4-1-17.png)

18.	Also notice the Device Tree viewer shows the property values for nodes.  Here, the property flags GPIO_PULL_UP and GPIO_ACTIVE_LOW combine to the value of 0x11.  This will be important in the next section when we modify this property.  

    ![Button Node Properties](./pictures/training-zephyr-4-1-18.png)

##  4.2 Modify a board devicetree file
Now that we found the button-1 GPIO node in the board’s devicetree source file, we will modify its properties, and see how it changes the behavior of the button sample application.  We will change this pin to be active-high, and confirm that the button event in the app now occurs on the rising-edge of the button release.
1.	The board devicetree file mimxrt1060_evk.dts is already open in the editor.  Modify the gpios property for the button-1 node highlighted below, and change it to GPIO_ACTIVE_HIGH.  Save the file (Ctrl-S).
    ```c
    gpio_keys {
            compatible = "gpio-keys";
            user_button: button-1 {
                    label = "User SW8";
                    gpios = <&gpio5 0 (GPIO_PULL_UP | GPIO_ACTIVE_HIGH)>;
            };
    };
    ```
2.	Build the button project.

3.	Wait for the build to complete, and then **Refresh the Device Tree viewer**.

    ![Refresh Devicetree](./pictures/training-zephyr-4-2-3a.png)

    The viewer will take some time to parse the devicetree, and then will show the property update.  Notice the property value for the flags has now changed from 0x11 to 0x10.

    ![New Button Property](./pictures/training-zephyr-4-2-3b.png)

4.	Debug the button project.

5.	Continue executing the application.  

    ![Continue Debug](./pictures/training-zephyr-4-2-5.png)

6.	Press the button SW5 on the board.  Notice the green LED is now off until the button is pressed.  And using the Serial Monitor, notice the Console prints now when the button is released, on the rising-edge of the GPIO signal.

    Button sample Console output
    ```
    *** Booting Zephyr OS build zephyr-v3.3.0 ***
    Set up button at gpio@400c0000 pin 0
    Set up LED at gpio@401b8000 pin 8
    Press the button
    Button pressed at 1043892328
    ```

7.	Stop the debugger

    ![Stop Debug](./pictures/training-zephyr-4-2-7.png)

##  4.3 Create a devicetree overlay file for UART baud rate
In the last section, we changed the hardware configuration by modifying the board’s devicetree file.  That source file is used by every application built for that board.  That is a common method when working with a custom board, which would likely be managed in your personal repository, not in the public Zephyr repository.  For a custom board, it is best to clone an existing board using a similar SOC, like NXP’s EVK boards.  And then modify that new board’s files to match your hardware and applications.  For the specific steps to clone a board, see [Zephyr’s Board Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/board_porting.html).

In this section, we will modify the devicetree using a different method: called an overlay file.  Overlays work with the existing devicetree files, rather than modifying the original files.  The devicetree properties in the overlay files will override the same settings in the board and SOC devicetree files.  Basically, the board files create a default hardware configuration used for most applications.  But if one application wants a small change to the hardware configure, it can add a simple overlay file.  Since Zephyr has hundreds of sample and test applications that run on the same boards, some Zephyr applications use overlay files when hardware changes are required.  For example, Zephyr ADC driver sample at [samples/drivers/adc/boards](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/drivers/adc/boards) has many board overlay files for different boards, which specify the channel properties for the ADC example.  If you test your own application on an EVK, overlay files are a good option to configure the hardware for your needs.

In this lab section, we will create a simple overlay that changes the baud rate of the lpuart1 used for the Console.  The first steps will use the MCUXpresso Device Tree viewer to confirm the default baud rate setting.

1.	In VS Code, return to the Device Tree viewer.  Expand the chosen group, and **click on the “zephyr,console” node**.  The viewer will find the line in the MIMXRT1060-EVK board file, which points this chosen node to the lpuart1 node.  Notice the viewer gives us the full devicetree path to this node on the left: it’s the sub-node uart, in the SOC node.

    ![LPUART Node](./pictures/training-zephyr-4-3-1.png)

2.	In the Device Tree viewer, **expand the SOC node**.

    ![Expand SoC Node](./pictures/training-zephyr-4-3-2.png)

3.	Scroll down to the UART nodes, and **expand the first node lpuart1**.  The properties for that node are listed.  For the baud rate, **click on the property current-speed**.  The viewer finds this property setting in the board file, and we confirmed the default baud rate is 115,200.  Notice the viewer shows the current-speed value is 0x1C200; this is the hex equivalent of 115,200.

    ![LPUART Node Config](./pictures/training-zephyr-4-3-3.png)

Now that we learned how to confirm the default baud rate, and what that rate is, we will create an overlay file to change that baud rate.

4.	In the Device Tree viewer, scroll to the bottom.  There is a group listed for Overlay files.  Currently, there are no overlay files for this application.  **Click this line to create one**.

    ![Create Overlay](./pictures/training-zephyr-4-3-4a.png)

    When adding an overlay file, the viewer adds a file to this project.  The viewer names the file after the board name associated with this project, in this case mimxrt1060_evkb.overlay.  The viewer also opens this file in the editor.  After creation, this overlay file is an empty template.

    ![Empty Overlay Template](./pictures/training-zephyr-4-3-4b.png)

5.	Modify the file mimxrt1060_evkb.overlay, and **add the 3 highlighted lines below** to override the lpuart1 property.  Save this file (Ctrl-S).

    ```c
    / {
    };

    &lpuart1{
            current-speed = <57600>;
    };
    ```

6.	Clean the project.  Note that asking VS Code to build the project right now will not work.  The build system will not detect that a new overlay file was added to the application, so it will think nothing has changed since the last build.  To force the build system to include the new file, go to the MCUXpresso view, right-click the button project, and **select Clean Selected**.

    ![Clean Project](./pictures/training-zephyr-4-3-6a.png)

    The Output tab will print the progress during the clean and rebuild, and show the Clean finishes when the Build files are written.

    ![Clean Output](./pictures/training-zephyr-4-3-6b.png)

7.	Refresh the Device Tree viewer.

    ![Refresh Devicetree](./pictures/training-zephyr-4-3-7a.png)

    The viewer will take some time to parse the devicetree, and then will show the property update.  Notice the property value for the current-speed has now changed from 0x1C200 to 0xE100.

    ![New UART Node Speed](./pictures/training-zephyr-4-3-7b.png)

8.	Debug the button project (which will also build the project).

9.	Continue executing the application.  

    ![Continue Debug](./pictures/training-zephyr-4-3-9.png)

10.	The Serial Monitor shows a bunch of garbage characters were received.  Or you may find the Serial Monitor is not receiving any characters.  Oops, we forgot to update the baud rate to match our devicetree change.

    ![View Monitor Baud Rate](./pictures/training-zephyr-4-3-10.png)

11.	Click the **Stop Monitoring button**.  Then, change the **baud rate to 57,600**.

    ![Correct Monitor Baud Rate](./pictures/training-zephyr-4-3-11.png)

12.	Click the **Start Monitoring button** with the new baud rate setting.

    ![Start Monitoring](./pictures/training-zephyr-4-3-12.png)

13.	In the debugger pop-up, **click the Restart button**.

    ![Restart Debug](./pictures/training-zephyr-4-3-13.png)

14.	click the Continue button.

    ![Continue Debug](./pictures/training-zephyr-4-3-14.png)

15.	Much better.  This confirms the devicetree overlay file we added changed the lpuart1 baud rate to 57,600.

    ![Valid Monitor Values](./pictures/training-zephyr-4-3-15.png)

##  4.4 Clean up after lab
This Devicetree lab has completed.  But the following steps will clean up the VS Code workspace:
1.	Stop the Debugger

    ![Stop Debug](./pictures/training-zephyr-4-4-1.png)

2.	Close all Editor tabs.  Right-Click on a tab, and select **Close All**.
3.	If this is the last lab and you are done using the board, you should disconnect the Serial Monitor.  Find the Serial Monitor view, and click **Stop Monitoring**.

    ![Stop Monitoring](./pictures/training-zephyr-4-4-3.png)

4.	If you are done with this NXP laptop, or want to revert the workspace, see the first section “Revert lab workspace” in the lab guide ***Zephyr_VS_Code_hello_world_lab***.  These steps cover deleting projects from the VS Code workspace, and reverting the Zephyr Git repo.

### Additional Resources
-	[Zephyr Devicetree documentation](https://docs.zephyrproject.org/latest/build/dts/index.html)
-	[Zephyr Devicetree HOWTOs](https://docs.zephyrproject.org/latest/build/dts/howtos.html)
-	[Devicetree specifications](https://www.devicetree.org/specifications/)
-	[Deep Dive in Zephyr Device model](https://www.youtube.com/watch?app=desktop&v=sWaxQyIgEBY&list=PLzRQULb6-ipG39tVb-DEkIoSS5wQlbK6i&index=8&ab_channel=ZephyrProject)
-	[Zephyr’s Board Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/board_porting.html)
-	Webinar with more Devicetree training: [Application Portability Made Easy With Zephyr OS and NXP](https://www.nxp.com/design/training/application-portability-made-easy-with-zephyr-os-and-nxp:TIP-APPLICATION-PORTABILITY-MADE-EASY-WITH-ZEPHYR)   
