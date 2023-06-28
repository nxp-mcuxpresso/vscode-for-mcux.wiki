
# Software Repository Installation

The first operation in the proposed development flow in MCUXpresso for VS Code is to install a software repository. A software repository may have different sources supported by this extension: MCUXpresso SDK, Open-CMSIS-Packs, or Zephyr.

In order to achieve this, go to the MCUXpresso for VS Code extension, INSTALLED REPOSITORIES option and press the '+' symbol in the upper right of the toolbar (*Help text will display 'Import Local/Remote Repository' when hovering over symbol. Alternatively use link found in Quickstart Panel*)

>**NOTE:** The big blue "Import repository" button is only available until the first repository is imported to the workspace.

![Import SDK](./pictures/nxp-import_sdk.png)

---
## MCUXpresso SDK

NXP provides a large series of open source drivers, middleware, and reference example applications to speed your software development. These come in different flavors:

- *[GitHub](https://github.com/NXPmicro/mcux-sdk)* repository 

- Zip package SDK built upon preferred HW target, host OS, toolchain at *[MCUXpresso SDK](https://mcuxpresso.nxp.com/en/welcome)*

- Open-CMSIS-Pack standard for software delivery.  Packs can be browsed/selected within supported IDEs and then downloaded locally from a dedicated NXP server.

MCUXpresso for VS Code offers the possibility to install and use these sources with this extension.

### Import remote Git repository

A special tab option on the Import repository view will allow the user to specify the details about the remote repository.

![Install remote SDK](./pictures/nxp-import-sdk-remote.png)

Once this process is finished, INSTALLED REPOSITORIES will display all downloaded SDKs from that repository.

![Installed remote SDK](./pictures/nxp-view_installed_sdk.png)

By default, "main" revision is set. If other revision is needed, check the expanded list.

![Install revision SDK](./pictures/nxp-sdk-revisions.png)

>**NOTE:** In order to speed up the import process, the default operation does not clone entire examples content but only names in order to offer to the user the possibility to select them. The example sources are then downloaded only when a specific example template is used to create a project. Still, if you want a full download from the beginning (keep in mind that this will take an increased amount of time) just unselect *Clone all examples* checkbox.

![Clone examples](./pictures/nxp-import-sdk-clone.png)

### Import standalone MCUXpresso SDK zip archive

Another possibility is to install an MCUXpresso SDK from a zip archive (Downloaded from *[MCUXpresso.NXP.com](https://mcuxpresso.nxp.com/en/welcome)*).

![Install archive SDK](./pictures/nxp-import-sdk-archive.png)

## Zephyr

For Zephyr repository installation, please follow Zephyr related documentation on [Zephyr](Working-with-Zephyr)

## Import remote Open-CMSIS-Pack repository

For Open-CMSIS-Pack repository installation, please follow Open-CMSIS-Pack related documentation on [Open-CMSIS-Pack](Working-with-OpenCMSISPack)

# Other repository operations

## Import local Git repository

If a user already has a software repository in a local directory, they can directly import the folder by using *"LOCAL GIT"* option/

![Install local GIT](./pictures/nxp-import-sdk-local.png)

## Remove or delete a repository

Each repository can be removed from visible area (still, it will continue to exist on disk),

![Remove repository](./pictures/nxp-import-sdk-remove.png)

or completely deleted from view and from disk.

![Delete repository](./pictures/nxp-import-sdk-delete.png)

## Repository restoration

If a repository is removed from view but some information is required by a project, the repository can be restored.

![Restore repository](./pictures/nxp-import-sdk-restore.png)

## Source Control extension

Once a repository is installed, the Source Control view within Visual Studio Code will track all sub-repositories that constitute the given git repository.  This is a useful utility for monitoring changes made during development.

![Source control repository](./pictures/nxp-source-control-gitsdk.png)

[home](Home)