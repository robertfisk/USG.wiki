The USG firmware supports mass storage devices, keyboards and mice, as well as different options for each device type. You can customize your firmware build using the options below. Because the v1.0 hardware has no user-controllable switches, this configuration must be done at compile-time. This means you will need to have a [firmware development environment](https://github.com/robertfisk/USG/wiki/Firmware-Development-Environment) set up.

The build configuration is stored in these files:

```
Upstream/Inc/build_config.h

Downstream/Inc/build_config.h
```

Remember to set the same options in both Upstream and Downstream. See [this comment](https://github.com/robertfisk/USG/issues/3#issuecomment-286888048) for the reasons why. 

### Device Support Options
Comment out any devices you don't want to support.

```
#define CONFIG_MASS_STORAGE_ENABLED
#define CONFIG_KEYBOARD_ENABLED
#define CONFIG_MOUSE_ENABLED
```

### Read-only Mode
This option will cause the USG to block any attempt to write to mass storage devices.

```
#define CONFIG_MASS_STORAGE_WRITES_PERMITTED
```

### HID Bot Detection
**(Experimental)**
This option is a defense against [type 3 bad USB attacks](https://github.com/robertfisk/USG/wiki/Technical-Details-for-the-Curious#type-3-attacks-evil-functionality-in-plain-sight). It measures the randomness of inputs arriving from human input devices to determine whether the user is a genuine human or a bot.

```
#define CONFIG_KEYBOARD_BOT_DETECT_ENABLED
#define CONFIG_MOUSE_BOT_DETECT_ENABLED
```

Insufficient randomness from the attached HID device will cause a temporary input lock, and a red LED double-flash every second. Further insufficiently random inputs will cause a permanent input lock.

This feature is still at the experimental stage, so please [open a new issue](https://github.com/robertfisk/USG/issues) if bot detection doesn't work for you.
