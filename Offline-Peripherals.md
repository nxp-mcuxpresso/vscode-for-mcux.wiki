# Offline Peripherals

MCUXpresso for VS Code provides a way to inspect the peripheral registers without the need for an active debug session. Registers are shown with the fields, but of course without the actual values. Instead the view shows the reset value for the registers.

![Offline Peripherals View](./pictures/offline-peripherals-view.png)

>**Note:** Holding the mouse over the bit field, it will show a tooltip that includes the detailed description for the current value and also the descriptions for the other possible values.

![Offline Peripherals View Bit Field Information](./pictures/offline-peripherals-view-bit-info.png)

The view provides three ways of importing peripherals:
1. From a local file. To load an SVD that is saved on the disk push the “Import SVD file from disk” button.
2. For the device/core used by the selected project. To load the project's corresponding SVD file push the “Load peripherals for device used by selected project” button. Then select the project from the dropdown list.
3. From a list of available devices. To load the peripherals for selected device push the “Load peripherals for selected device” button. In the dropdown list first select the repository, then the specific device.

![Importing SVD File](./pictures/offline-peripherals-import-svd-file.png)

