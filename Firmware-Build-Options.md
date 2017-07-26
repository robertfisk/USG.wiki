The USG firmware supports mass storage devices, keyboards, and mice. If you want to disable support for one or more of these, read on!

Because the v1.0 hardware has no user-controllable switches, this configuration must be done at compile-time. This means you will need to have a [firmware development environment](https://github.com/robertfisk/USG/wiki/Firmware-Development-Environment) set up.

Remember to set the same options in both Upstream and Downstream. See [this comment](https://github.com/robertfisk/USG/issues/3#issuecomment-286888048) for the reasons why. The build configuration is stored in these files:

`Upstream/Inc/build_config.h`

`Downstream/Inc/build_config.h`

### Device support options
Comment out any devices you don't want to support.

`#define CONFIG_MASS_STORAGE_ENABLED`

`#define CONFIG_KEYBOARD_ENABLED`

`#define CONFIG_MOUSE_ENABLED`

### Read-only mode
Comment this out if you want the USG to block attempts to write to the storage device.

`#define CONFIG_MASS_STORAGE_WRITES_PERMITTED`
