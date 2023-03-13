# Flash Programmer

In addition to Flash and (Mass) Erase shortcuts available on the executable context menu:

![Flash erase quick access options](./pictures/nxp-debug-program-erase.png)

, there is a customized (by debug probe type) view providing extended set of options for flashing, erasing and various other actions depending on the probe type and connected board (Kinetis boards support **Resurrect** for example).

![Flash Programmer](./pictures/nxp-flash.png)

## Flash Programmer Command Preview

The Command Preview allows dumping the actual commands used in the operation. The preview can be generated without having any probe or board connected and is useful in certain scenarios (e.g. debugging a failed flash operation).

The preview can be accessed by pressing the **Preview** button next to **Run** button. This will open a new text editor window with the information used in the flash operation.

![Flash Programmer Preview](./pictures/nxp-flash-preview.png)

>**NOTE:** Because the generated command line does not require a debug connection, the debug probe (see the *\<Insert Probe Serial here\>* field in the picture above) should be filled if the command will be executed on a real debug probe.

## Flash Programmer Options and Parameters

* Interface - the protocol (SWD / JTAG) that will be used for the flash operation; available only on SEGGER probes;
  
* Speed - the speed of the connection; custom values can be added by directly typing into the combo and pressing *'Use'*; available only on SEGGER probes;
  
* Format - allows to specify the format of the executable and optionally apply a memory offset;

* Reset target on execution - will reset the board after the flash operation has successfully completed;

* Halt target on execution - will halt the board after the flash operation has successfully completed;

* Additional options - additional CLI arguments that will be appended to the command; available only on SEGGER probes;

* Erase all flash banks - will fully erase all of the memory regions; available only on SEGGER probes;

* Erase by sector - will erase sector by sector instead of doing a mass erase; available only on LinkServer probes;

* Keep wizard open upon completion - whether the Flash Programmer wizard will be kept open after the flash operation. 
>**NOTE:** the wizard will remain open regardless of this option if the operation fails.

[home](Home)