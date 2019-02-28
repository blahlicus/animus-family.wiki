# Building

## *nix

### Taking a backup of the factory settings

If you have a diverge 4 then flashing the keyboard resets all of the factory settings
and might render your keyboard unusable. As such you might want to take a backup.
Having old states is also super convenient if you plan on working with the source.


The state of the keyboard consists of things like pin numbers, keyboard layout and refresh rate, and is separate to the firmware.

```bash
stty -F /dev/ttyACM0 cs8 19200 ignbrk -brkint -imaxbel -opost -onlcr -isig -icanon -iexten -echo -echoe -echok -echoctl -echoke noflsh -ixon -crtscts
dd if=/dev/ttyACM0 of=backup bs=1 count=5120 &
sleep 1
printf '\0\1\2\3\2' > /dev/ttyACM0
```

To restore the settings
```bash
stty -F /dev/ttyACM0 cs8 19200 ignbrk -brkint -imaxbel -opost -onlcr -isig -icanon -iexten -echo -echoe -echok -echoctl -echoke noflsh -ixon -crtscts
printf '\0\1\2\3\1' > /dev/ttyACM0
dd if=backup of=/dev/ttyAMC0 bs=1 count=5120
```


### Build and flash

```bash
# Install dependencies
arduino-cli lib install HID HID-Project Wire FastLED

# Apply patches
cp arbites-3/libraries/diff/src/HID-APIs/* ~/Arduino/libraries/HID-Project/src/HID-APIs/

# Compile the firmware
cd arbites-3/source/animus/
arduino-cli -b "arduino:samd:arduino_zero_native" compile .

# Flash the keyboard
# The port may be different on your platform
# If you have a split keyboard, repeat this step for both halves
arduino-cli -b "arduino:samd:arduino_zero_native" -p "/dev/ttyACM0" upload .
```


## Rescuing a bricked diverge 4

If something goes wrong during a flash it is possible to brick the keyboard
to the point where it no longer shows up as connected to your computer.

If this happens, unscrew the back cover and touch a wire (or something else conductive)
between the holes labeled `GND` and `RESET` in the upper left corner of the PCB.

Your keyboard should eventually show up on your computer and you'll be able to flash it.