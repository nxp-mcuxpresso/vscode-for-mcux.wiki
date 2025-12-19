# Zephyr Lab RT1060 Hello World

##   Objectives

In this lab, you will learn:
- How to import an example from the Zephyr Repo in the VS Code workspace
- How to build, clean, debug, and run the example
- How to connect the Serial Monitor for UART console
- How to navigate and edit files in the Explorer view

##   Hello_World Lab
After successfully installing Zephyr and setting up the VS Code extension for MCUXpresso, let’s go through the detailed steps to run the Zephyr *hello_world* application on the RT1060 EVKB.

###  1. Import *hello_world*  
1.	To import the *hello_world* application from the Zephyr Repository, click **Import example from Repository** in the Quickstart Panel.

    ![Import example from repo](./pictures/training-zephyr-install-import-example.png)
<br/>

2.	Select the following board settings to import the example:
-	For selecting the board, type **RT1060** to find the board **arm/mimxrt1060_evkb**. 
Make sure that the board ends with ‘B’ for the EVK**B**.
-   For selecting the example, type **hello** to find the application **samples/hello_world**
-   For application type, select **Repository Application**.
-   Click **Import** and the example should be added to the PROJECTS view.

    ![Import example project](./pictures/training-zephyr-rt1060-hello-import.png)
    <br/>

###  2. Build the application
The *hello_world* project needs to build the application image. After the code builds without any errors, the application can be run on the EVK board. 

3.	Build the project by clicking the **Build Project** icon. 

     ![Build project](./pictures/training-zephyr-1-3-2a.png)

     After the build, the Terminal view displays the memory usage (or compiler errors if any).

     ![Build output](./pictures/training-zephyr-rt1060-hello-memory.png)

###  3. Connect Serial Monitor to the board
To use the Serial Monitor integrated into VS Code, connect the micro-USB cable to J1 to power the EVK. 
The onboard debugger provides a USB-UART bridge to interface with the Serial monitor.

4.	Connect the Serial monitor to the EVK’s **COM port** and select the **Baud rate**. The screenshots show the EVK enumerates as COM5, but the COM port number may be different for you.  To capture the data sent over UART, click **Start Monitoring**. It can be disconnected by clicking **Stop Monitoring** after debug.

     ![Serial Monitor](./pictures/training-zephyr-rt1060-start-serial-monitor.png)
     <br/>

5.	If the serial monitor view is disabled, right-click on the panel and select the Serial Monitor option.

     ![Serial Monitor option](./pictures/training-zephyr-1-3-5.png)
     <br/>

6.	Optional settings for the Serial Monitor:
    6.1.	To add a monitor for another COM port select **Open an additional monitor**. 
    6.2.	Click the **clear output** **terminal**. 
    6.3.	Click the **gear** icon for additional settings (data bits, stop bits, parity, DTR, RTS). 
    6.4.	To send a message to the serial terminal, type the command in the text box.

     ![Settings for Serial Monitor](./pictures/training-zephyr-1-3-6.png)
     <br/>

###  4. Debug the application

This section uses the GDB debugger to connect to the MCU, and program the flash.  

7.	Click the play icon to **Debug** the application:

     ![Debug project](./pictures/training-zephyr-1-4-7.png)
     <br/>

8.	The execution will pause, and a debugger toolbar pops up at the top of VS Code.  To continue execution click **Continue** on the debug options.

     ![Continue debugging](./pictures/training-zephyr-continue-debugger.png)
     <br/>

9.	In the Serial Monitor view, the application prints the boot banner during the startup code and halts at main().  The boot banner also includes the version of Zephyr used in the build.  In main(), the application prints `hello world`.

     ![Hello_World printed to Console](./pictures/training-zephyr-rt1060-hello-prints.png)
     <br/>

###  5. Clean up after lab

This lab is completed.  But the following steps will clean up the VS Code workspace:

10.	 Click **Stop** to end the debug session.

     ![Stop Debugger](./pictures/training-zephyr-stop-debugger.png)
     <br/>

11.	Close all Editor tabs.  Right-Click on a tab, and select **Close All**.

     ![Close All Tabs](./pictures/training-zephyr-1-5-11.png)

12.	If this is the last lab and you are done using the board, you should disconnect the Serial Monitor.  Find the Serial Monitor view, and click **Stop Monitoring**.

    ![Stop hello-world Serial Monitor](./pictures/training-zephyr-rt1060-stop-serial-monitor.png)
    <br/>

---
> Lab completed.  Return to the RT1060 Zephyr Labs Overview [Training Zephyr Getting Started RT1060](./Training-Zephyr-Getting-Started-RT1060.md)
