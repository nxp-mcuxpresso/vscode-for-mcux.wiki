# Energy Measurement

The Energy Measurement view enables the measurement of energy consumption using MCU-Link Pro debug probe
or boards that incorporate the power measurement circuit.

## Import Energy Measurement Archive

The Import Energy Measurement Archive button can be used to load data from an Energy Measurement archive. The archive can be generated with the MCUXpresso IDE Energy Measurement feature, using a MCU-Link probe.

An Energy Measurement archive contains a binary file with all the recorded data and a csv file with the configuration settings.

![ImportArchive](./pictures/nxp-energy-import-button.png)

After importing the selected archive, a new entry for offline analysis is added in the ANALYSIS view.

The Offline Energy Measurement entry displays a summary of the imported data: the minimum value (min), the average value (avg), the maximum value (max), the time interval (deltaT) and the energy consumption (E). The energy consumption is displayed if the Target Power source was used to collect data.

![ImportValues](./pictures/nxp-energy-import-values.png)

The imported configuration details are displayed on the tooltip. These are the used probe and data source.

![Tooltip](./pictures/nxp-energy-import-entry-tooltip.png)


## Unregister Energy Measurement Archive

The Unregister Energy Measurement Archive button can be used to remove the selected offline analysis entry from the ANALYSIS view.

![Unregister](./pictures/nxp-energy-unregister-archive.png)


## Energy Measurement preferences

The Energy Measurement File Path preference is used to set the desired location of the decompressed archive.

![EnergyPreference](./pictures/nxp-energy-file-path-preference.png)

