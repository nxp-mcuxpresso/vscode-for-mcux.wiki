Debug session relies on C/C++ extension from Microsoft and on LinkServer, Segger J-Link and PEmicro debug probes support.

Projects view provides a debug button for each project. This will trigger a debug session considering the executable built for current selected build configuration.

The debugger features consist of standard debug views (call stack, watchpoints, breakpoints, stepping, run control, etc.) as offered by [Microsoft C/C++ extension](https://code.visualstudio.com/docs/cpp/cpp-debug).

![Debug](./pictures/nxp-debug.png)

If selected first time for that particular project, the user will be asked to select from available debug probes.

![Debug probe](./pictures/nxp-debug-select-probe.png)

After starting a debug session, the "Terminate Debug" button can be used to terminate all debug sessions associated with that project.

![Terminate Debug](./pictures/nxp-debug-terminate.png)

## Debug Probes view

Debug Probes view displays all available probes, grouped by their provider (i.e. Segger, NXP LinkServer, PEmicro). Initially, if software for them is not installed, the Debug Probes view will visually indicate this information. Follow [dependencies installation](https://github.com/nxp-mcuxpresso/vscode-for-mcux/wiki/Dependency-Installation) chapter to find how to get MCUXpresso Installer and install the debug probes software.

![Software debug probes na](./pictures/nxp-debug-probes-na.png)

Once installed, a tooltip on each debug probe type will indicate installation path. If multiple installations are found, the newest version will be considered.

![Software debug probes installed](./pictures/nxp-debug-probes-installed.png)

Each installed debug probe will display a documentation icon, linking to the available documentation for each type.

![Software debug probes doc](./pictures/nxp-debug-probes-doc.png)

The projects currently being debugged are shown under the corresponding probe. A refresh button will force re-reading the list of available probes.

![Debug refresh probe list](./pictures/nxp-debug-refresh-probes.png)

## Reset debug probe selection

Once a debug probe is selected for a project, that probe will be selected by default for further debug sessions. If the user needs to select another probe, a "Reset probe selection" option is available for each project. If selected, then the probe selection dialog will be displayed again at next debug session.

![Debug refresh probe list](./pictures/nxp-debug-reset-probe-selection.png)

## Flash operations

Quick access links to program the flash or to fully erase the flash are available on the project context menu.

![Flash erase quick access options](./pictures/nxp-debug-program-erase.png)

In case of flash operation, a dialog will ask to confirm (or to select in case of multiple binary files are found) the image file you want to program.

![Flash options](./pictures/nxp-flash-quick.png)

## Attach to target

In case only attach to running target is needed (so no download, reset or other "intrusive" debug operations to be performed), simply right click on the project and select "Attach" instead.

![Attach](./pictures/nxp-attach.png)

>**Note:** The attach option can be set permanently by going to the project Explorer view -> .vscode -> launch.json and setting `"mcuxAttach": "true"` ("true" is a string). After this, both the "Debug" and "Attach" buttons perform an attach. Multicore secondary projects have attach enabled by default.

## Serial Console

[Serial Monitor](https://github.com/microsoft/vscode-serial-monitor) from Microsoft, added by default by MCUXpresso extension, can be used to monitor UART or Semihosting traffic.

![Serial Monitor](./pictures/nxp-serial-monitor.png)

## Semihosting support

Projects can be configured to support semihosting (IO operations using the debug probe). In order to achieve this, first step is to build the project for semihosting (default is for UART):
- go to the used Build Configuration of the project, select the "Edit" icon, select "Semihost" for Debug Console Type. Finish by pressing the "Save" button to save your changes.

![Semihosting Configure](./pictures/nxp-debug-semihosting.png)

 or
- directly modify DEBUG_CONSOLE property in the CMakePresets.json file of the project. Keep in mind that each build configuration can have its own settings. When modifying the CMakePresets.json file make sure you modify the build configuration you are using.

![Semihosting Configure 2](./pictures/nxp-debug-semihosting-cfg.png)

For an MCUXpresso SDK project, Serial Monitor will automatically connect to the semihosting port when the debug session is launched.

The semihosting port can be configured for each individual probe type using `semihostPort` fields from the mcuxpresso-tools.json file. If the field is not provided, a suitable port will be chosen automatically before each debug session.

![Semihosting Flow](./pictures/nxp-debug-semihosting-flow.png)

## Multicore debugging

In a multicore scenario, a debug session must be started for each core individually.
The primary core should be debugged first.
The active debug session can be switched using the dropdown next to the debug bar, or directly from the callstack.

For more details see [Multicore-Examples-on-LPC55S6x-and-MCUXPresso-SDK](Multicore-Examples-on-LPC55S6x-and-MCUXPresso-SDK).

![Debug Sessions in Callstack](./pictures/nxp-debug-sessions-bar.png)

![Debug Sessions in Callstack](./pictures/nxp-debug-sessions-callstack.png)

>**Note:** For PEmicro, all the debug sessions on the same probe depend on the first debug session started on that probe.
As a consequence, when the first debug session closes all the dependant sessions also get closed.

## Remote GDB server

Usually a new GDB server is automatically started for each debug session.
The debugger can be configured instead to connect to a manually started GDB server via the `miDebuggerServerAddress` field in launch.json.

Steps:
1. Start the GDB server. For details regarding manually starting the GDB server, check the documentation specific for each probe type.
2. In launch.json, fill in `miDebuggerServerAddress` with the address the server is listening on. The address needs to be formatted as `<host>:<port>`.
3. Debug.
4. Select the probe type you are debugging with. The selection is saved in `mcuxRemoteProbeType` and is reused for future remote debug sessions.

>**Note:** Manually providing `debugServerPath` together with `miDebuggerServerAdrress` will still spawn a local server.

![Remote GDB server Flow](./pictures/nxp-debug-remote-flow.png)

## Additional symbol files

In a typical debug scenario, a project is built, programmed into flash and debugged. However, a common requirement may be to debug via a bootloader, or debug additional code preloaded (into flash) generated by another project(s).
For a good debug experience, symbolic information (and source) for additional project code must be made available to the debug environment.
Symbolic information from additional projects can be added directly to the `setupCommands` section in the `launch.json` file as shown below:

```json
"setupCommands": [
	{"text": "add-symbol-file ~/symbols/app1.elf"}
	{"text": "add-symbol-file ~/symbols/app2.elf"}
],
```

## Custom debug options

There are specific debug options available for each probe type, which can be accessed from the mcuxpresso-tools.json file, under the `debug` field.

The options currently available are as follows:
- `linkserver`:
	- `device` : Device name.
	- `core` : Core name.
	- `gdbPort` : GDB server port.
	- `semihostPort` : Semihosting telnet port.
- `pemicro`:
	- `device` : Device name.
	- `core` : Core index.
	- `speed` : Shift frequency in KHz. Default 5000.
	- `usejtag` : Sets the communication style to JTAG. Default false.
	- `gdbPort` : GDB server port.
	- `semihostPort` : Semihosting telnet port.
- `segger`:
	- `device` : Device name.
	- `interface` : Target interface. Default "SWD".
	- `speed` : Interface speed. Decimal value (kHz), 'adaptive' or 'auto'. Default 4000.
	- `rtos` : RTOS plugin passed to -rtos option. If the file extension is missing, it is automatically added based on the current OS.
	- `scriptFile` : Selects a specific J-Link script file to use.
	- `resetAfterLoad` : Issue a reset command after load. If given a number, it indicates the J-Link reset strategy to be used. Ignored in attach mode.
	- `gdbPort` : GDB server port.
	- `semihostPort` : Semihosting telnet port.
	- `swoPort` : SWO port.

## Debug without repository information

Sometimes the project that will be debugged does not have an associated repository or, even if it has, the necessary information is not present in that repository.

In this the case the extension allows starting the debug session, but will ask the user to provide the necessary information.

For example, on LinkServer extension will first present a list of all the devices supported.

![LinkServer devices](./pictures/nxp-linkserver-devices.png)

Additionally, if you select a multicore device, a new list with the available cores will be displayed.

![LinkServer cores](./pictures/nxp-linkserver-cores.png)

## Debug without building the project

Sometimes you might need to debug without building the application.
In this case you just need to change the variable `mcuxSkipBuildWhenDebug` value from the default "false" value to "true" in the launch.json file of your project.

![skip build when debuggging](./pictures/nxp-debug-without-rebuild.png)

If the project was built before then a incremental build will not be performed, and the existing executable will be used to debug otherwise the debug session will fail since in this case a build is required.

## RTOS View

"Embedded Tools" extension from Microsoft, added by default by MCUXpresso extension, provides an RTOS data viewer. The RTOS View becomes visible when going into debug mode. For more details please follow [RTOS Object View](https://learn.microsoft.com/en-us/cpp/embedded/rtos-view) documentation.

![RTOS View](./pictures/nxp-rtos-view.png)

>**Note:** Zephyr applications require some additional configurations, see [RTOS View - Zephyr](https://learn.microsoft.com/en-us/cpp/embedded/rtos-view#zephyr) documentation. For more details about setting Kconfig symbols please follow [Kconfig graphical interface](Working-with-Zephyr.md#kconfig-graphical-interface-for-zephyr-kernel-configuration) and [Zephyr KConfig](https://docs.zephyrproject.org/latest/build/kconfig/setting.html) documentation.

[home](Home)
