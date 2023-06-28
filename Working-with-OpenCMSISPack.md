# Open-CMSIS-Pack


## Import remote repository
Similar with MCUXpresso SDK, *REMOTE* tab option on the *Import repository* view will allow the user to specify the details about the remote repository.

![Install remote Zephyr](./pictures/nxp-import-opencmsis-remote.png)


## Manage imported repository
The context menu for an Open-CMSIS-Pack repository offers additional options for managing the installed packs.

To add one or multiple packs to selected repository:
- Select *Add Open-CMSIS-Pack package(s)* from the context menu

![Add Open-CMSIS Pack](./pictures/nxp-opencmsis-addPackMenu.png)

- Choose the location of the pack(s) that will be imported

![Open-CMSIS Pack Location](./pictures/nxp-opencmsis-addPackType.png)

- When selecting *Local file(s)...*, a file browser will allow you to select one or multiple packs to be installed.
- When selecting *Remote index...*, a list of the packs available in the remote index will be displayed.

![Open-CMSIS Remote Index](./pictures/nxp-opencmsis-remoteIndex.png)

Multiple selection is supported. Press *OK* at the end to install the packs.

To remove pack(s) from the selected repository:
- Select *Remove Open-CMSIS-Pack package(s)* from the context menu

![Remove Open-CMSIS Pack](./pictures/nxp-opencmsis-removePackMenu.png)
- Choose one or more packs from the list of installed packs

![Remove Open-CMSIS Pack](./pictures/nxp-opencmsis-removePack.png)

Packs can also be removed using the inline icon:

![Inline Remove Open-CMSIS Pack](./pictures/nxp-opencmsis-removePackInline.png)

It is also possible to view the license for a certain pack.

![Open License for Open-CMSIS Pack](./pictures/nxp-opencmsis-packLicense.png)

If a newer version of the packs are available online, use the context menu to *Update Repository*.

![Update Open-CMSIS Pack Repository](./pictures/nxp-opencmsis-updateRepository.png)


## Create a project

Go to *Import Example* viewer as explained on [Create and build project](Create-Project) and select the Open-CMIS Pack repository.

[home](Home)