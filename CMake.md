## CMake Variables

CMake variables can be defined and passed to CMake during builds. For example with Zephyr, building with a shield board uses a CMake variable to include the shield of the devicetree and Kconfigs in the build. When building for the [G1120B0MIPI](https://docs.zephyrproject.org/latest/boards/shields/g1120b0mipi/doc/index.html) display shield with command line, `-DSHIELD=g1120b0mipi` is added to the command for CMake.

CMake variables can also be added in a VS Code project with the MCUXpresso extension. After creating/importing the project, open the project file `.vscode/cmake-kits.json`. Add the variable to the `cmakeSettings` group. In this example, the line `"SHIELD": "g1120b0mipi"` was added.

![cmake-kits.json](./pictures/nxp-cmake-variable-json.png)

Save the file, clean and build the project. Now the new CMake variable is included in the build.

[home](Home)
