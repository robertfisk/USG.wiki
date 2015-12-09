## Introduction
This page describes (very roughly) the steps required to set up a full firmware development environment with JTAG programming and debugging. For those just looking to load firmware on their USG, the embedded microprocessors from ST also support bootloading firmware over USB or TTL-serial. However I have not yet investigated or tested these options. So before I get around to it, interested readers are referred to the BOOT0 jumper on the Olimex development boards, and the web search term "STM32 bootloader".

Note: The instructions below are written without any testing whatsoever. I may have forgotten something!

## Install firmware development environment
1. Follow the excellent documentation to [install GNU ARM Eclipse](http://gnuarmeclipse.github.io/install/). You will need the ARM Toolchain, Windows Build Tools if you run Windows, OpenOCD, Eclipse CDT, and the GNU ARM Eclipse plugins. And finally set up a new workspace according to the instructions.

2. Clone the USG repository, and make sure you checkout the correct branch. Use the USG_0.9 branch if you have DIY v0.9 hardware, or the USG_1.0 branch if you have prototype v1.0 hardware.

3. Import the Upstream and Downstream folders into your Eclipse workspace. Because the USG reverses the USB paradigm of a host being 'higher' than a device, 'Upstream' refers to the processor connecting to your host computer, and 'Downstream' refers to the processor connecting to your attached USB device.

4. Attempt to build the Upstream and Downstream projects. This is where you find out if you configured your tools correctly, and whether I forgot something important!

## Load the firmware
1. Follow the instructions to [configure OpenOCD with GNU ARM Eclipse](http://gnuarmeclipse.github.io/debug/openocd/). You will need to do this separately for the Upstream and Downstream projects. When you come to the Debugger tab of the Debug Configuration window, configure OpenOCD for the correct development board by specifying the olimex_stm32_h40x.cfg configuration files handily placed in the corresponding project's root folder.

2. Attach your JTAG debugger to each development board in turn, and from the debug menu choose "Upstream Debug" for the H405 board, and "Downstream Debug" for the H407 board. The firmware will be flashed permanently into the processors, and you can then disconnect the debugger.