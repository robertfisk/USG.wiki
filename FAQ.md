This page will attempt to answer all your questions about the USG!

### **Q.** Can I use a hub with the USG?

**A.** The USG does not support hubs on it's downstream (device) side, for a very good reason. A malicious USB device can hide a hub inside itself to connect a second function, which can then do unexpected and bad things to your computer. See Type 2 (hidden functionality) attacks [in the introduction](https://github.com/robertfisk/USG/wiki#badusb).

So the rule is one USG, one USB device.

Note that you can use hubs on the USG's upstream (computer) side. However this does come with a security risk, as that hub can also be programmed as a BadUSB and attack your computer. Think twice before using a hub, particularly one that has been attached to another computer.

