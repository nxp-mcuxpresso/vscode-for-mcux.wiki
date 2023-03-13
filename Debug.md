# Debug Cortex M core

Debug session relies on C/C++ extension from Microsoft and on Segger J-Link and LinkServer debug probes support.

Projects view provides a debug button for each project. This will trigger a debug session considering the executable built for current selected build configuration.

The debugger features consist of standard debug views (call stack, watchpoints, breakpoints, stepping, run control, etc.) as offered by [Microsoft C/C++ extension](https://code.visualstudio.com/docs/cpp/cpp-debug).

![Debug](./pictures/nxp-debug.png)

If selected first time for that particular project, the user will be asked to select from available debug probes.

![Debug probe](./pictures/nxp-debug-select-probe.png)

## Debug Probes view

Also, Debug Probes view displays all available probes, sorted by their provider (i.e. Segger, NXP LinkServer). A refresh button will force re-reading the list of available probes.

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

In case only attach to running target is needed (so no download, reset or other "intrusive" debug operations to be performed), simply go to project Explorer view -> .vscode -> launch.json and modify mcuxAttach property to "true".

![Attach](./pictures/nxp-attach.png)

## Serial Console

"Serial Monitor" from Microsoft, added by default by MCUXpresso extension, can be used to monitor UART traffic.

![Serial Monitor](./pictures/nxp-serial-monitor.png)

## Semihosting support

Projects can be configured to support semihosting (IO operations using the debug probe). In order to achieve this, first step is to build the project for semihosting (default is for UART):
- right click on the project, select Configure -> Set Debug Console Type then choose "Semihost" type

![Semihosting Configure](./pictures/nxp-debug-semihosting.png)

 or
- directly modify DEBUG_CONSOLE property in project, .vscode/cmake-kits.json file.

![Semihosting Configure 2](./pictures/nxp-debug-semihosting-cfg.png)

The second step is to configure a console for semihost printing. Our recommendation is to use Serial Monitor view described in the previous section. This can be used as following:
1. Select a TCP port for semihost to communicate with the debugger in mcuxTelnetPort field on launch.json file
2. Debug project
3. Configure the Serial Monitor
4. Run the application and follow the console IO operations

![Semihosting Flow](./pictures/nxp-debug-semihosting-flow.png)

>**NOTE:** If the mcuxTelnetPort field is not set, alternative method to configure the Serial Monitor is to identify the default semihost port set by the debugger connection (this can be detected in the Debug Console log) and to use that port for TCP port configuration. But this supposes that at each debug session, a new port is generated so Serial Monitor should be reconfigured. For this reason, we recommend setting mcuxTelnetPort field to preserve the same port between consecutive debug sessions.
>![Semihosting Port](./pictures/nxp-debug-semihosting-port.png)

[home](Home)