# Integrated Development Environment

[Visual Studio Code](https://code.visualstudio.com/) is recommended as IDE.

Since CMake is used in this project, almost every other IDE can be used.

To use VSCode effectively, the following plugins are recommended:
- [C/C++](https://github.com/Microsoft/vscode-cpptools.git)
- [C++ Intellisense](https://github.com/austin-----/code-gnu-global)
- [CMake Tools](https://github.com/microsoft/vscode-cmake-tools)
- [EditorConfig](https://github.com/editorconfig/editorconfig-vscode.git)

To setup the project, simply start VSCode in the root folder. To build the binary, the toolchain *armgcc_toolchain* must be selected.

You should now see that CMake creates the project without errors.

```console
[cmake] Google Tests: OFF
[cmake] Coverage reporting: OFF
[cmake] Generate documentation: OFF
[cmake] Toolchain File: ../squidDrone/cmake/gnu_arm_stm32_toolchain.cmake
[cmake] Configuring done
[cmake] Generating done
```

Now switch to the CMake view and click on *Build*. The build should run without errors.