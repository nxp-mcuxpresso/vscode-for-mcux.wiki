# <center> MCUXpresso for Visual Studio Code </center>
# <center> Zephyr Lab Guide: Installation and Preparation </center>
### <center> August 15, 2023 </center>

# Objectives
In this lab, you will learn to install/import the tools below.  This guide is written for Windows10.  But Linux or MacOS can also be used following similar steps.  
-	Visual Studio Code
-	MCUXpresso Extension for VS Code
-	Dependencies for Zephyr development, including the Zephyr SDK
-	Zephyr Repository in VS Code
-	MCUXpresso SDK Repository in VS Code

# Software Versions
The steps in these lab guides should also work with later versions of these tools.  But this lab guide was written with the following versions:
-	MCUXpresso extension for VS Code v1.0.68
-	[MCUXpresso Installer](https://www.nxp.com/lgfiles/updates/mcuxpresso/MCUXpressoInstaller.exe) v1.0.88
-	Zephyr v3.4.0
-	Zephyr SDK v0.16.1
-	LinkServer v1.2.45

# Installation Lab
## 1. Install VS Code and the MCUXpresso extension
1.   To install Visual Studio Code (VS Code), download the installer here: https://code.visualstudio.com/download	
<br/>

2.	Open VS Code, and install the MCUXpresso extension.  

    Click the Extensions view (Ctrl+Shift+X) in VS Code. Click the search field at the top of the Extensions view, and enter `mcuxpresso`.  

	Click the `Install` button to install the extension.  

    ![Install Extension](./pictures/training-zephyr-0-1-2.png)

    The MCUXpresso extension will be added to the Installed list after successful installation.
<br/>

##  2. Install the Zephyr dependencies and debugger tools

3.   Open the MCUXpresso Extension.  In the Quickstart Panel, click `Open MCUXpresso Installer`.

![Open MCUXpresso Installer](./pictures/training-zephyr-0-2-3.png)
<br/>

4.   We need to install the Zephyr Developer option to support CMake, Python, the Zephyr SDK (includes the GCC build tools) and other Zephyr dependencies. We also need to install the LinkServer software pack for NXP LinkServer debug probe. 

> **Note** this lab guide assumes a LinkServer debug probe is used, which is default on this EVK.  When using other supported debug probes, this Installer can also install Segger JLink and PEmicro tools. 

After selecting the install options, click the Install button. The status bar at the bottom displays the status of the installation. 

![Installer for Zephyr](./pictures/training-zephyr-0-2-4.png)

##  3.   Import the software repositories
    
5.	To import the Zephyr repository, open the MCUXpresso view in VS Code and click Import Repository. 

    ![Import Repository](./pictures/training-zephyr-0-3-2.png)
<br/>

6.	Select the folder location `C:\Users\...\zephyrproject` and Zephyr Repository.  For revision, the Importer defaults to the latest Zephyr release, shown here as v3.4.0.  NXP recommends starting with the latest Zephyr release.  When finished, click Import. The repository should be added to the Installed Repository view once the import is successful.

    ![Import Zephyr Repository](./pictures/training-zephyr-0-3-4.png)

    > **Note** This import step takes a long time to clone the Zephyr repo, and dependency repos (currently 55!).  VS Code shows a pop-up with the status of the West tool as it clones all the repos. 
<br/>

7.	Optionally, the MCUXpresso SDK repository can be imported the same way.  This is not required when working with Zephyr.  But the [[Zephyr Lab Debug]] guide shows how to add the Peripheral Register view to the debugger, and this requires some SVD files located in the MCUXpresso SDK repository.  To add this repo, select the folder location: 

    **C:\Users\\...\mcux-sdk**

    ![Import MCUX Repository](./pictures/training-zephyr-0-3-5a.png)
<br/>

    The repositories are successfully added to the Installed Repository view once the import is successful.

  ![Installed Repositories](./pictures/training-zephyr-0-3-5b.png)
<br/>

8.	To import any example application from the Zephyr Repository, click **Import example from Repository** in the Projects view. The Zephyr SDK installed is selected automatically as the default SDK (if no other SDK version is located in the same path).

    ![Import Zephyr Example](./pictures/training-zephyr-0-3-6.png)

8.	To make sure the installation is done right, follow the steps in the [[Zephyr Lab Hello World]] guide to run the hello_world example from the Zephyr repo for the RT1060 EVKB.

> Lab completed.  Return to the Zephyr Labs Overview [[Training Zephyr Getting Started RT1060]]
