# The USG is Good, not Bad
The USG is a firewall for your USB ports. It connects between your computer and an untrusted USB device, isolating the badness with an internal hardware firewall.

![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%20usage%20diagram.png)

# Why do I need a USG?
Your computer automatically trusts every device you plug into it. But every USB device is actually a small embedded computer (microprocessor) that runs software you cannot control. And that software can [easily attack your computer.](https://srlabs.de/badusb/)

There are three ways a BadUSB device can attack your computer.

1. _**Exploit a USB driver:**_ By supplying malicious data, a bad device can exploit bugs in your USB host driver, or any of the hundreds of USB device drivers found on modern operating systems. These drivers run with system privileges and are rarely tested against malformed input. Finding an exploit in your USB driver stack is not difficult!

2. _**Hidden evil functionality:**_ What appears to be a single USB device can actually contain more than one function. The hidden function can perform any action allowed by the USB standard, including executing system commands or intercepting network traffic. Only 100% legitimate USB commands are used, so you can't defend against this by fixing USB driver bugs. Here's [a good example.](http://www.netragard.com/netragards-hacker-interface-device-hid)

3. _**Evil functionality in plain sight:**_ This is where a USB device performs only the function you expect, but still manages to do bad things. Perhaps the best example is a mass storage device which maliciously alters its saved data on-the-fly (presented by SR Labs on [page 16 of this presentation](https://srlabs.de/blog/wp-content/uploads/2014/11/SRLabs-BadUSB-Pacsec-v2.pdf)). Like the hidden-functionality attacks above, only legitimate USB commands are used and concerned users have no way of defending themselves.

# How does it work?
The USG contains two [STM32F4 microprocessors](http://www.st.com/content/st_com/en/products/microcontrollers/stm32-32-bit-arm-cortex-mcus/stm32f4-series.html) communicating over a high-speed serial link. This internal link forms a firewall barrier that effectively blocks malicious USB commands from reaching your computer.

![](https://github.com/robertfisk/USG/blob/USG_0.9/Doc_images/USG%20internal%20diagram.png)

### Type 1 Attacks: USB Driver Exploits
USB driver exploits work by sending malformed or unexpected input to your computer's USB drivers. The USG blocks these attacks by passing data through an internal serial link with a very simple protocol. Only a limited number of safe commands are accepted by the receiving microprocessor, so no malformed or unexpected data can be transmitted through the USB bus. This effectively blocks USB driver exploits (type 1 attacks).

### Type 2 Attacks: Hidden Evil Functionality
Type 2 attacks use completely legitimate USB commands, so they cannot be stopped by fixing vulnerabilities in USB drivers. But the USG, being a hardware device, can enforce rules designed to block hidden USB functionality:

- _**Only one device attached at a time:**_ By supporting only one attached device, we eliminate attacks that use a hidden device to perform unexpected actions.

- _**No run-time device class changes:**_ Once a USB device is enumerated through the USG, it cannot re-enumerate itself as a different device class until power is removed and reapplied to the USG. This stops attacks where a device unexpectedly changes its functionality to perform malicious actions.

### Type 3 Attacks: Evil Functionality in Plain Sight
Type 3 attacks also use completely legitimate USB commands, where the device you plug in performs malicious actions. Defending against this type of attack requires rules specific to the attached device. For example, the mass storage class could encrypt blocks before they reach the USB device, rendering man-in-the-middle attempts futile. Or the human interface device (HID) class might block keystrokes arriving faster than a reasonable human typing speed. This firmware functionality is still under development.

# What devices does the USG support?
The USG currently supports mass storage devices (flash drives), keyboards, and mice. Future firmware revisions may add extra devices and other goodies.

# How do I get a USG?
Custom hardware is coming soon. If you want to try out the USG, at this point in time you will have to build one yourself. The [DIY Hardware page](https://github.com/robertfisk/USG/wiki/Hardware-(DIY-v0.9)) will show you how to build a USG v0.9.

# Firmware Development
See here for how to set up a firmware development environment and [install firmware on your USG.](https://github.com/robertfisk/USG/wiki/Firmware-Development-Environment)

# LED Diagnostics
The USG has two LEDs to indicate fault conditions. Find out [what the blinkenlights mean.](https://github.com/robertfisk/USG/wiki/LED-Diagnostics)

# Any more questions?
[**Read the FAQ!**](https://github.com/robertfisk/USG/wiki/FAQ)

