This page will attempt to answer all your questions about the USG!

### **Q.** What operating systems does the USG support?

**A.** The USG will work with any USB-compatible operating system, including Windows, Mac OS, and Linux.

### **Q.** What devices does the USG support?

**A.** Right now, the USG supports mass storage (flash drives) and HID mice. Keyboard support is coming soon.

### **Q.** If I use a USG, will my computer will never catch a virus again?

**A.** The USG protects you against low-level USB attacks from devices including from flash drives. But it cannot protect you from viruses stored inside the drive's file system as this data is in a higher-level layer, above the USB bus. You should consider hardening your operating system, or use virtualisation to isolate attacks inside a sacrificial virtual machine.

### **Q.** Can I use a hub with the USG?

**A.** The USG does not support hubs on it's downstream (device) side, for a very good reason. A malicious USB device can hide a hub inside itself to connect a second function, which can then do unexpected and bad things to your computer. See Type 2 (hidden functionality) attacks [in the introduction](https://github.com/robertfisk/USG/wiki#badusb).

So the rule is one USG, one USB device.

Note that you can use hubs on the USG's upstream (computer) side. However this does come with a security risk, as that hub can also be programmed as a BadUSB and attack your computer. Think twice before using a hub, particularly one that has been attached to other computers.

### **Q.** Can the USG protect the firmware on my device from a malicious host computer?

**A.** Yes. The USG uses two microprocessors to create a bi-directional firewall, and only a restricted set of commands are allowed to pass through. So a malicious host cannot alter a USB device's firmware.

### **Q.** How fast is the USG?

**A.** Version 1 of the USG uses 12Mbps hardware, so your mass storage transfers will run at around 1Mbyte per second. If you want to see faster speeds, support the project so I have more incentive to spend the significant money required to develop faster hardware!

### **Q.** Does it have a red flashing light to tell me when a USB device is bad?

**A.** No*. It is not possible to determine whether a USB device is good or bad. A bad device may 'act good' for days or weeks before launching an attack. A bad device may also use host profiling to determine whether it is connected to a vulnerable host (your computer) or not (your USG), and alter its behavior accordingly.

*Actually yes. The USG does have flashing error LEDs. But they can only tell you that something has gone wrong, due to buggy devices or problems with the USG's firmware. They cannot tell you with any certainty whether a BadUSB attack has been attempted. The good news is that whatever the cause of a fault, the USG will immediately shut down and disconnect itself from your computer before flashing the error LEDs. Read more about the [LED fault codes here.](https://github.com/robertfisk/USG/wiki/LED-Diagnostics)

If you have a device that consistently causes the USG to error out, you you probably don't want to bypass the USG and connect it directly to your computer. That would defeat the purpose of the USG! Try to find another USB device to perform the same function.

