The USG contains two [STM32F4 microprocessors](http://www.st.com/content/st_com/en/products/microcontrollers/stm32-32-bit-arm-cortex-mcus/stm32f4-series.html) communicating over a high-speed serial link. This internal link forms a firewall barrier that effectively blocks malicious USB commands from reaching your computer.

![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%20internal%20diagram.png)

## Why is USB insecure?
Your computer automatically trusts every device you plug into it. But every USB device is actually a small embedded computer (microprocessor) that runs software you cannot control. There are three ways a [BadUSB](https://srlabs.de/badusb/) device can attack your computer:

### Type 1 Attacks: USB Driver Exploits
USB driver exploits work by sending malformed or unexpected input to your computer's USB drivers. Your computer likely has hundreds of USB device drivers installed, and a programming error in any one of them leaves you exposed. 

**_How the USG protects you:_** The USG blocks these attacks by passing data through an internal serial link with a very simple protocol. Only a limited number of safe commands are accepted by the receiving microprocessor, so no malformed or unexpected data is transmitted to your computer. This effectively blocks USB driver exploits.

### Type 2 Attacks: Hidden Evil Functionality
What appears to be a single USB device can actually contain more than one function. The hidden function can perform any action allowed by the USB standard, including [executing system commands](http://www.netragard.com/netragards-hacker-interface-device-hid) or [intercepting network traffic](https://opensource.srlabs.de/projects/badusb/wiki/BadAndroid). Only 100% legitimate USB commands are used, so you can't defend against this by fixing driver bugs. But the USG, being a hardware device, can enforce rules designed to block hidden USB functionality:

- _**Only one device attached at a time:**_ By supporting only one attached device, we eliminate attacks that use a hidden device to perform unexpected actions.

- _**No run-time device class changes:**_ Once a USB device is enumerated through the USG, it cannot re-enumerate itself as a different device class until power is removed and reapplied to the USG. This stops attacks where a device unexpectedly changes its functionality to perform malicious actions.

### Type 3 Attacks: Evil Functionality in Plain Sight
Type 3 attacks also use completely legitimate USB commands, where the device you are using performs malicious actions. Defending against this type of attack requires rules specific to the attached device. For example, the mass storage class could encrypt blocks before they reach the USB device, rendering man-in-the-middle attempts futile. Or the human interface device (HID) class might block keystrokes arriving at an unrealistic speed.

This HID 'bot detect' feature is implemented in the latest firmware source. Follow the instructions [here](https://github.com/robertfisk/USG/wiki/Firmware-Build-Options) to build firmware with bot detection enabled. This feature will be added to the USG's standard firmware in due course.