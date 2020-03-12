
# Frequently Asked Questions

- [Which branch should I use?](#which-branch-should-i-use)
- [How do I setup a BLTouch?](#how-do-i-setup-a-bltouch)
- [Why does the temperature fluctuate?](#why-does-the-temperature-fluctuate)

## Which branch should I use?
2.0.x is Marlin's 2.0.x branch with the default Ender 3 config applied. S-curve acceleration is enabled and linear advance is enabled with a default K factor of 0.0, which means it does not do anything unless you set the K factor in the menu or with the M900 command, or if your slicer is setup to use the M900 command such as Cura's [LInear Advance Plugin](https://github.com/fieldOfView/Cura-LinearAdvanceSettingPlugin)

2.0.x-bltouch adds BLtouch and bilinear auto bed leveling, but SD card support is removed so printing must be done over USB, e.g. using OctoPrint/OctoPi.

The controller is limited by it's 128K memory so it's best to go through Configuration.h and Configuration_adv.h with a little trial and error to see what's best for your setup. Enabling Linear Advance, SD card support and BLtouch+ABL all at the same time is possible but will require tuning to your setup.

## How do I setup a BLTouch and Auto Bed Leveling (ABL)?
A good starting config is to enable (i.e. uncomment) the following:
#define AUTO_BED_LEVELING_BILINEAR 
#define RESTORE_LEVELING_AFTER_G28
#define Z_SAFE_HOMING

Then set NOZZLE_TO_PROBE_OFFSET with the values from your probe mount. If your probe mount design didn't come with offset values, you will need to measure.

## Why does the temperature fluctuate?
The hotend heater uses [PID control](https://en.wikipedia.org/wiki/PID_controller) and needs to be calibrated to each system. The default K values are for a stock Ender 3 system and won't work for all configs. First ensure that the heater and thermistor modules are securely mounted in the heater block, and tighten the screws if there is any movement. Then follow one of the many [PID Tuning Guides](https://reprap.org/wiki/PID_Tuning) or walkthrough videos available.