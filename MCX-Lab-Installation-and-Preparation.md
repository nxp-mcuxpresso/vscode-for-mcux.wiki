# <center> MCUXpresso for Visual Studio Code </center>
# <center> MCX Lab Guide: Installation and Preparation </center>
### <center> March 5, 2024</center>

# Objectives
In this lab, you will learn to install/import the tools below.  This guide is written for Windows10.  But Linux or MacOS can also be used following similar steps.  
-	Visual Studio Code
-	MCUXpresso for VS Code Extension
-	Tool Dependencies for MCUXpresso development
-	MCX SDK Repositories in VS Code
-   FreeMASTER Run-Time Debugging Tool

# Software Versions
The steps in these lab guides should also work with later versions of these tools.  But this lab guide was written with the following versions:
-	MCUXpresso for VS Code Extension v1.6.47 (or newer)
-	MCUXpresso Installer v1.2 b142
-	FRDM-MCXN947 SDK 2.14.0
-   FRDM-MCXA153 SDK 2.14.0
-	LinkServer v1.4.85
-   FreeMASTER 3.2

# Installation Lab
## 1. Install VS Code and the MCUXpresso extension
1.   To install Visual Studio Code (VS Code), download for the correct platform here: https://code.visualstudio.com/download	
<br/>

2.	Open VS Code, and install the MCUXpresso extension.  

    Click the Extensions view (Ctrl+Shift+X) in VS Code. Click the search field at the top of the Extensions view, and enter `mcuxpresso`.  

	Click the `Install` button to install the extension.  

    ![Install Extension](./pictures/mcx-gs-install-1.png)

    The MCUXpresso extension will be added to the Installed list after successful installation.  

##  2. Install MCUXpresso dependencies and debugger tools

3.   Open the MCUXpresso Extension.  In the Quickstart Panel, click `Open MCUXpresso Installer`.  
    ![Open MCUXpresso Installer](./pictures/mcx-gs-install-2.png)


4.   We need to install the MCUXpresso SDK Developer option to support CMake, Python, compiler and other dependencies. We also need to install the LinkServer software pack for NXP LinkServer debug probe. We also need to install the ARM GNU toolchain. 

> **Note** this lab guide assumes a LinkServer debug probe is used, which is default on this EVK.  When using other supported debug probes, this Installer can also install Segger JLink and PEmicro tools. 

After selecting the install options, click the Install button. The status bar at the bottom displays the status of the installation. 

![Installer for MCX](./pictures/mcx-gs-install-3.png)

> ***Note: Restart VS Code for New Installation and Environment Variables to be recognized.***

##  3.   Import the software repositories
    
5.	To import the  repository, open the MCUXpresso view in VS Code and click Import Repository.  
![Import Repository](./pictures/training-Zephyr-0-3-2.png)  

6.	> **Note** Click on Remote Archive, Select a location(c:\nxp\mcx\sdk) to store the SDK, Choose Package, Choose Version, Choose Agree to Import and Import. The repository should be added to the Installed Repository view once the import is successful.

    ![Import MCX Repository](./pictures/mcx-gs-install-4.png)

    > **Note** This import step takes a long time. Around 2 minutes.  

7. Install the 2nd SDK to support the FRDM-MCXA153 by repeating Steps 5 and 6.  (Replacing MCXN with MCXA)  
    The repositories are successfully added to the Installed Repository view once the import is successful.  
    ![Installed Repositories](./pictures/mcx-gs-install-5.png)  

8.	OPTIONAL INFORMATION:  To import any example application from an MCUXpresso SDK, click **Import example from Repository** in the Projects view.  
You also need to select the toolchain, the board and the project.

    ![Import MCX Example](./pictures/mcx-gs-install-6.png)

9.  FreeMASTER Installation  
FreeMASTER is a user-friendly real-time debug monitor and data visualization tool that enables runtime configuration and tuning of embedded software applications.  The tool is used for some examples in the Application Code Hub.  
Follow the installation instructions included on [FreeMASTER NXP Community Page](https://community.nxp.com/t5/FreeMASTER-Knowledge-Base/FreeMASTER-3-0-Installation-Guide/ta-p/1101507)  

> ***Installation and Preparation Completed.  Your are ready to start the Application Code Hub labs***  
Return to [Getting Started with MCX using Application Code Hub](./Getting-Started-with-MCX-using-Application-Code-Hub.md)


