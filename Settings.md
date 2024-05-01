The NXP MCUXpresso for VS Code extension provides various settings the user can use to set up the environment.

To configure these settings, open the Settings editor from the Command Palette (Ctrl+Shift+P) with Preferences: Open Settings and search __MCUXpresso__.

![Settings](./pictures/nxp-mcuxpresso-settings.png)
 
## Python settings

![Python Settings](./pictures/nxp-python-settings.png)

>**Note**: Changes made to these settings are applied after restarting the extension.

### Virtual Environment setting

This setting allows to user to configure the Python virtual environment. There are three options available:

- auto: use the Python virtual environment created by MCUXpresso Installer;
- custom: use the Python virtual environment configured by the user;
- off: do not use a Python virtual environment, use the native Python installation instead;

>**Note**: When using the __custom__ option, you must also set the path to the Python virtual environment.

### Virtual Environment Path setting

This setting allows to user to provide the path to the Python virtual environment. This setting it is taken into consideration only when the virtual environment setting is set to __custom__.

### Virtual Environment Show Notification setting

This setting allows to user to enable/disable notifications related to the use of the virtual environment.

When the __auto__ or __custom__ option is selected and the path to the associated virtual environment is invalid, the extension will continue to use the native Python installation and a warning message will be displayed.

![Invalid Venv Path](./pictures/nxp-invalid-venv-warning.png)

The user can use the __Do Not Show Again__ button to avoid receiving this message again when the use a virtual environment is not intended.

### West Path setting

This setting allows the user to set the path to the 'west' tool. This setting is taken into consideration only when the virtual environment is disabled.


>**Note**: The __Virtual Environment__ and __Vitual Environment Path__ settings are also available as Workspace settings.
![Python Workspace Settings](./pictures/nxp-python-workspace-settings.png)

