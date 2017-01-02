This page shows you how to connect a JTAG adapter so you can develop or debug the USG's firmware. If you only want to install the latest firmware version, head over to the [DFU Firmware Upgrade](https://github.com/robertfisk/USG/wiki/DFU-Firmware-Upgrade) page to do it directly over USB.

## DIY v0.9 Hardware
Simply order an Olimex ARM-USB-TINY-H programmer from [Olimex](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-TINY-H/) or [Digikey](http://www.digikey.co.nz/products/en/development-boards-kits-programmers/programmers-emulators-and-debuggers/799?k=arm-usb-tiny-h) when you buy your development boards. Other OpenOCD-compatible programmers with a standard ARM JTAG 2x10 pin connection will also work.

Connect the programmer's cable to either the Upstream or Downstream board as required. The programmer will provide 5v power to the target board if USB is not connected.

![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%200.9%20JTAG.jpg)

## v1.0 Hardware
You will need the following:
* Olimex ARM-USB-TINY-H programmer from [Olimex](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-TINY-H/) or [Digikey](http://www.digikey.co.nz/products/en/development-boards-kits-programmers/programmers-emulators-and-debuggers/799?k=arm-usb-tiny-h) (or other compatible programmer).
* Olimex ARM-JTAG-20-10 adapter from [Olimex](https://www.olimex.com/Products/ARM/JTAG/ARM-JTAG-20-10/) or [Digikey](http://www.digikey.co.nz/product-detail/en/olimex-ltd/ARM-JTAG-20-10/1188-1016-ND/3471401).
* 2x5 pin 0.05" through-hole header such as [this one from Digikey](http://www.digikey.co.nz/product-detail/en/amphenol-fci/20021111-00010T4LF/609-3712-ND/2209072). Mention you want to develop with JTAG when you order your USG, and I will add one to your order!

Open the USG's case with a blunt knife or other flat tool.

![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%201.0%20open%20case.jpg)

Insert the 2x5 pin header into the end of the JTAG cable (the long-pin side), then press the cable end down onto the USG's circuit board. Choose the Upstream or Downstream side as required. This JTAG connector does not power the board, so you will have to connect to a computer or USB power source in order to load firmware.

![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%201.0%20JTAG%201.jpg)
![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%201.0%20JTAG%202.jpg)

## Next Steps
Head to the [firmware page](https://github.com/robertfisk/USG/wiki/Firmware-Development-Environment) to get developing and debugging!

