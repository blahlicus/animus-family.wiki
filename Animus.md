Animus is the entry point of the firmware, below are it's contents:

## Variables
### Private
unsigned long PreviousMillis: used with the `MillisLoop(void)` function to count time like a pseudo-RTOS
unsigned long CurrentMillis: used with the `MillisLoop(void)` function to count time like a pseudo-RTOS
bool ReadyMillis: used with the `MillisLoop(void)` function to count time like a pseudo-RTOS
byte RefreshCounter: used with `Global.RefreshDelay` for hardware key debouncing purposes

### Public
none

## Functions
### Private
void [MillisLoop(void)](#void-MillisLoop(void/))




#### void MillisLoop(void)