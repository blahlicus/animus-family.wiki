Animus is the entry point of the firmware, below are it's contents:

## Variables
### Private
* `unsigned long PreviousMillis`: used with the `MillisLoop(void)` function to count time like a pseudo-RTOS
* `unsigned long CurrentMillis`: used with the `MillisLoop(void)` function to count time like a pseudo-RTOS
* `bool ReadyMillis`: used with the `MillisLoop(void)` function to count time like a pseudo-RTOS
* `byte RefreshCounter`: used with `Global.RefreshDelay` for hardware key debouncing purposes

### Public
none

## Functions
### Private
* `void MillisLoop(void)`: used by `Animus.Loop(void)` as a real time counter

### Public
* `void Begin(void)`: startup function, runs once during startup, initialises other module startups
* `1void Loop(void)`: while function that loops during firmware runtime, handles everything
* `void PrePress(byte val, byte type)`: called by the while loop before `PressKey` to handle preconditions
* `void PressCoords(byte x, byte y)`: called by the while loop before `PressKey` to expose physical key coordinates to modules
* `void PressKey(byte val, byte type)`: call this to signal for a keystroke to be sent to the host computer
* `void ReleaseKey(byte val, byte type)`: call this to signal for a keystroke to be released
* `void SwitchLayer(bool increment)`: used to switch between keyboard layers
* `void RotateLayer(byte val)`: bitwise switch between layers
* `void KeyScan(void)`: called by `Animus.Loop` to scan the physical status of the key matrix
* `bool Async1MSDelay(void)`: called by `Animus.Loop` for real time operations
* `bool Async5MSDelay(void)`: called by `Animus.Loop` for real time operations