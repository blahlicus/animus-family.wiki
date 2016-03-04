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