# Debugging on the Nucleo32 using one of two methods

## Method 1: STMCube IDE 1.3
### Prerequisites
* Version 1.3 of STMCube IDE to be obtained from [ST homepage](https://www.st.com/en/development-tools/stm32cubeide.html)
* USB access to Nucleo32 board must be working

### Setup procedure (draft)
1. Checkout branch to build from
2. Add all relevant include Pathes to Properties -> C/C++ Build -> Settings -> MCU GCC Compiler -> Include paths and MCU G++ Compiler -> Include paths
3. Launch STMCube IDE.
4. In the **Project Explorer** do a **right click -> Import...**
5. Select option **General -> Projects from Folder or Archive**, click Next
6. As Import source choose **Directory** and browse to the **squidDrone** folder inside the repo structure (i.e. if you cloned into SquidDrone choose SquidDrone/squidDrone), click **Finish**

### Debugging
The project structure should now be shown in the **Project Explorer** with all include and source paths set correctly.<br>
Now select the project itself by clicking on the top entry in the project explorer tree and then click the hammer symbol or do a **right click -> Build Project**.<br>
The binary is now generated and can be examined under the **Binaries** entry in the project explorer tree.<br>
Connect your Nucleo 32 board via the USB port.<br>
Next do a right click on the project and select **Debug As -> STM Cortex-M C/C++ Application** from the context menu.<br> 
If no Debug configuration exists, the creation dialog opens. It should not be necessary to make any changes there. Debug session can be launched by clicking **Debug** in the low right corner.<br>
As per default a hardware breakpoint is set at the main function.<br>

<br/><br/>
<br/><br/>
## Method 2: VSCode Cortex-Debug Plugin
### Prerequisites
* The VsCode Plugin [Cortex-Debug](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) has to be installed.
* STMCube IDE has to be obtained from [ST homepage](https://www.st.com/en/development-tools/stm32cubeide.html).
* In non-Windows Systems the shared library for the stlink usb connection provided by STM has to be added to the system library path. For example for Ubuntu 20.04 you have to create a new file in the folder ` /etc/ld.so.conf.d/ ` with a name ending in `.conf`. In my case this is `cortex_debug.conf` and it contains the path to the library folder of STM32CubeIde, in my case `/opt/st/stm32cubeide_1.3.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux64_1.3.0.202002181050/tools/lib/`. After you added the path you have to execute `ldconfig` to set the new configuration active.
* Make sure the STM32G431xx.svd file is present at the top level of the repository. You can get the .svd file from [the CMSIS tree](https://github.com/posborne/cmsis-svd/tree/master/data/STMicro).


### Setup
* Create a new launch config in `.vscode/launch.json`
```
{
    "configurations": [

        {
            "cwd": "${workspaceRoot}",
            "executable": "${workspaceRoot}/build/SquidDrone.elf",
            "name": "Squiddrone Stlink",
            "request": "launch",
            "type": "cortex-debug",
            "servertype": "stlink",
            "device": "STM32G431KB",
            "interface": "swd",
            "runToMain": true,
            "svdFile": <path to .svd file>,
            "armToolchainPath": <path to STM32CubeIde toolchain>,
            "gdbPath": <path to STM32CubeIde> arm-gdb,
            "stlinkPath": <path to STM32CubeIde stlink-gdb-server>,
            "stm32cubeprogrammer": <path to STM32CubeIde programmer>,
        }
    ]
} 
```
  * This is an example of mine, you need to adjust it to the paths that are correct for your system


```
{
    "configurations": [
        {
            "cwd": "${workspaceRoot}",
            
            "executable": "${workspaceRoot}/build/SquidDrone.elf",
            
            "name": "Squiddrone Stlink",
            
            "request": "launch",
            
            "type": "cortex-debug",
            
            "servertype": "stlink",
            
            "device": "STM32G431KB",
            
            "interface": "swd",
            
            "runToMain": true,
            
            "svdFile": "${workspaceRoot}/STM32G431xx.svd",
            
            "armToolchainPath": "/opt/st/stm32cubeide_1.3.0/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-arm-embedded.7-2018-q2-update.linux64_1.0.0.201904120901/tools/bin",
            
            "gdbPath": "/opt/st/stm32cubeide_1.3.0/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-arm-embedded.7-2018-q2-update.linux64_1.0.0.201904120901/tools/bin/arm-none-eabi-gdb",
            
            "stlinkPath": "/opt/st/stm32cubeide_1.3.0/plugins/com.st.stm32cube.ide.mcu.externaltools.stlink-gdb-server.linux64_1.3.0.202002181050/tools/bin/ST-LINK_gdbserver",
            
            "stm32cubeprogrammer": "/opt/st/stm32cubeide_1.3.0/plugins/com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.linux65_1.3.0.202002181050/tools/bin",
        }
    ]
}
```

### Debugging
* Press F5 to start debugging and choose the configuration with the name you gave it in the `launch.json`