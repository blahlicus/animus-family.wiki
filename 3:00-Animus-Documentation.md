## 3.00: Animus Documentation

This page contains technical documentation for each file and method within the core Animus driver.

### Contents
3.10: animus_main.ino  
3.11: void setup()  
3.12: void loop()  
3.13: void pressKey(char val, byte type)  
3.14: void releaseKey(char val, byte type)  
3.15: void releaseAllKey()  
3.16: void switchLayer(boolean increment)  
3.17: void rotateLayers(byte val)  
3.18: void resetPins()  
3.19: void keyScan()  




## 3.10: animus_main.ino

File containing all the major functions and variables for core animus functions.

Its member fields are as follows

| Member Name | Data Type | Description |
|---------|------|------|
| keyLayer | int | indicates the currently selected layer |
| tempLayer | int | indicates the currently selected layer and takes into consideration of temporary layer switches such as FN |
| keyState | int[][] | 2d array containing the status of each physical button (pressed or released) |
| previousState | int[][] | contains the `keyState` from the previous clock cycle for use in comparison |
| IS_MASTER | boolean | indicates whether the current device is the master device in the case of split keyboard implementation |
| pressedKey | boolean | indicates whether a key has been pressed since the last clock cycle, used by spaceFN |
| baudRate | int | indicates the serial port baud |

### 3.11: void setup()

Resides in animus_main.ino.

Arduino default method that runs once during device startup.

void modStartup() is called here.

### 3.12: void loop()

Resides in animus_main.ino.

Arduino default method that runs once every cycle.

Contains an asynchronous portion utilising the `checkMillis()` method, everything within `checkMillis()` is ran once per `checkMillis()` cycle (usually 10ms, check documentation on `checkMillis()` for more detail) and everything else is ran at full speed, this is useful for speed critical applications such as split keyboard communication.

`void modLoop()` is called here.

### 3.13: void pressKey(char val, byte type)

Resides in animus_main.ino

This function is called when a physical key is pressed or if it is called by an outside function.

`char val` and `byte type` contains the information needed to perform certain actions ranging from sending a keystroke to the host computer to switching layers on the keyboard.

`char val` is the value of the key to send and `byte type` contains the type information of the key, the table below contains all default key types and their behaviour.

| Type value | Name | Behaviour | Example |
|---|---|---|---|
| 0 | Keystroke | Sends a `char` with ASCII code `val` to the host computer | pressKey(97, 0) types 'a' on the host computer |
| 1 | FN key | Temporarily switches the current layer to layer `val` whilst the key is held down| presskey (1, 1) switches the current layer to 1 |
| 2 | spaceFN key | Temporarily switches the current layer to layer `val`, outputs a space character if no keys are pressed whilst the key is held down | presskey (1, 2) switches the current layer to 1 |
| 3 | Layer switch | `val` 0 or 1 lowers or increases the current layer by 1, any other value calls `rotateLayers(val)` | pressKey(1, 3) increases current layer by 1 |
| 5 | toggleFN key | Temporarily switches the current layer to layer `val`, behaves like a toggle button| presskey (1, 5) switches the current layer to 1 |

`void modKeyDown(val, type)` is called here, a lot of key types that are not in the core animus driver exists (such as media keys, NKRO toggles, etc) check out their respective mod documentation for more information.

### 3.14: void releaseKey(char val, byte type)

Resides in animus_main.ino

This function is called when a physical key is released or if it is called by an outside function.

For more details look at 3.13: void pressKey.

### 3.15: void releaseAllKey()

Resides in animus_main.ino.

This function releases all keys on the HID keyboard device, for more detail, check out documentation on AnimusKeyboard.cpp.

### 3.16: void switchLayer(boolean increment)

Resides in animus_main.ino.

This function increases or decreases `keyLayer` by 1, if `increment` is true that `keyLayer` is increased. if `keyLayer` is already at the maximum value, then it cycles back to the lowest possible value.

### 3.17: void rotateLayers(byte val)

Resides in animus_main.ino

This function rotates through the set of layer numbers encoded as a bitfield in `val`. The 8 bits in `val` allow for any combination of layers 0--7. For example, if bits 0, 1, and 7 are set to 1 (i.e., `val = 0x83`), then this function will advance through the sequence of layers 0, 1, 7, 0, 1, 7, ...

### 3.18: void resetPins()

Resides in animus_main.ino.

This function correctly prepares the physical pins on the atmega32u4 in preparation for matrix scanning.

This is only called once during startup or when a physical reset is needed.

### 3.19: void keyScan()

Resides in animus_main.ino.

This function scans the physical pins (as the keyboard matrix) and updates each physical key information to keyState[][].
