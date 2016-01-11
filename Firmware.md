## Introduction
This page describes the steps required to set up a full firmware development environment with JTAG programming and debugging. For those just looking to load firmware on their USG, the embedded microprocessors from ST also support bootloading firmware over USB or TTL-serial. However I have not yet investigated or tested these options. So before I get around to it, interested readers are referred to the BOOT0 jumper on the Olimex development boards, and the web search term "STM32 bootloader".

Note: The instructions below are written with minimal testing. I may have forgotten something!

## Install firmware development environment
1. Follow the excellent documentation to [install GNU ARM Eclipse](http://gnuarmeclipse.github.io/install/). You will need the ARM Toolchain, Windows Build Tools if you run Windows, OpenOCD, Eclipse CDT, and the GNU ARM Eclipse plugins. And finally set up a new workspace according to the instructions.

2. Clone the USG repository, and make sure you checkout the correct branch. Use the USG_0.9 branch if you have DIY v0.9 hardware, or the USG_1.0 branch if you have prototype v1.0 hardware.

3. Import the Upstream and Downstream folders into your Eclipse workspace. Because the USG reverses the USB paradigm of a host being 'higher' than a device, 'Upstream' refers to the processor connecting to your host computer, and 'Downstream' refers to the processor connecting to your attached USB device.

4. Copy the *.cfg file(s) from OpenOCD_scripts/board/ to your OpenOCD installation's /scripts/board/ folder. These files are used by the Eclipse project Debug & Run configurations.

## Build it!
On the Eclipse toolbar next to the 'Build' hammer, from the drop-down menu choose either the Debug or Release build configuration. A Release build will be smaller and faster, so choose this unless you intend to single-step through the code. The project should then build. This is where you find out if you configured your tools correctly, and whether I forgot something important!

## Load it!
Attach your JTAG debugger to each development board in turn, and from the debug menu choose "Upstream Release" or "Downstream Release" depending on which side of the USG you connect to. The firmware will be flashed permanently into the processors, and you can then disconnect the debugger.

The USG has two LEDs, and you should see them flash once when the USG is powered on. If you see them do anything else, check [the LED page](https://github.com/robertfisk/USG/wiki/LED-Diagnostics) to decode what went wrong.