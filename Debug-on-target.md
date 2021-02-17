# Debugging on the Nucleo32 using one of two methods:

## Method 1: STMCube IDE 1.3
## Prerequisites
* Version 1.3 of STMCube IDE to be obtained from [ST homepage](https://www.st.com/en/development-tools/stm32cubeide.html)
* USB access to Nucleo32 board must be working

## Setup procedure (draft)
1. Checkout branch 'dev_debug_hardware_stmcubeide'
2. Launch STMCube IDE.
3. In the **Project Explorer** do a **right click -> Import...**
4. Select option **General -> Projects from Folder or Archive**, click Next
5. As Import source choose **Directory** and browse to the **squidDrone** folder inside the repo structure (i.e. if you cloned into SquidDrone choose SquidDrone/squidDrone), click **Finish**

## Debugging
The project structure should now be shown in the **Project Explorer** with all include and source paths set correctly.<br>
Now select the project itself by clicking on the top entry in the project explorer tree and then click the hammer symbol or do a **right click -> Build Project**.<br>
The binary is now generated and can be examined under the **Binaries** entry in the project explorer tree.<br>
Connect your Nucleo 32 board via the USB port.<br>
Next do a right click on the project and select **Debug As -> STM Cortex-M C/C++ Application** from the context menu.<br> 
If no Debug configuration exists, the creation dialog opens. It should not be necessary to make any changes there. Debug session can be launched by clicking **Debug** in the low right corner.<br>
As per default a hardware breakpoint is set at the main function.<br>