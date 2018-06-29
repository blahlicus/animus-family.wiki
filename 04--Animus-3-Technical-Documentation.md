This page contains technical documentation for each file and method for Animus 3. This series of pages are designed for developers that are looking to work on Animus itself.

## Mode of Operation

The firmware is divided into different scopes by extensive usage of utility classes, each specific set of function has its own class, for example, the `PersMem` class (short for persistent memory) handles EEPROM operations.

The firmware starts at `Animus` where a typical startup section and a while loop exists, inside the while loop is the hardware scanner that scans the hardware button matrix, keystrokes are then sent by `AnimusKeyboard` which works as an interface for any HID library, in this case, the HID library used is the `ArduinoKeyboard`.

`Comms` handles RS-232 serial communications with the host PC for configuration purposes, it allows the host PC to modify settings, key layouts, etc without reflashing the firmware. In the case of modifying persistent data, `Comms` receives commands from the host PC then calls PersMem to edit the persistent data.

`Global` contains all global variables that are useful for other classes.

`Mod` provides event hooks and entry points to the main program for modules (All classes with the `Mod` prefix) that expands Animus's functionalities.

`PersisMem` handles persistent data manipulation, in the case of the Atmega32u4, it handles, the EEPROM.

## Contents
* [Animus](https://github.com/blahlicus/animus-family/wiki/Animus)
* AnimusKeyboard
* AnimusMedia
* ArduinoKeyboard
* Comms
* Global
* Mod
* ModDualRoles
* ModExample
* ModI2CGuest
* ModI2CHost
* ModLED
* ModMacro
* ModMedia
* ModModifier
* ModMouse
* ModSticky
* ModTapdance
* ModTemplate
* PersisMem