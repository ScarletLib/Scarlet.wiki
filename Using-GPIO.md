**Unfamiliar with GPIO? We have a whole [guide](https://github.com/huskyroboticsteam/Scarlet/wiki/General-GPIO-Tutorial) on it!**

Scarlet supports GPIO usage on the Beaglebone Black and Raspberry Pi, but all GPIO lines have the same core methods as required by the `Scarlet.IO.IDigitalIn`, `Scarlet.IO.IDigitalOut`, or `Scarlet.IO.IInterruptSource` interfaces (shown below).

### IDigitalIn Interface
* `void SetResistor(ResistorState Resistor)`
  * Sets the input resistor configuration. Select between `PULL_UP`, `PULL_DOWN` or `NONE`.
* `bool GetInput()`
  * Gets the current input state. `true` for high state, `false` for low.
* `void Dispose()`
  * Cleans up resources for others' use.

### IDigitalOut Interface
* `void SetOutput(bool Output)`
  * Sets the current output level. `true` for high, `false` for low.
* `void Dispose()`
  * Cleans up resources for others' use.

### IInterruptSource Interface
* `void RegisterInterruptHandler(EventHandler<InputInterrupt> Handler, IInterruptType Type)`
  * Registers an interrupt handler. The given method will be called when the selected type of transition occurs, which can be chosen from `FALLING_EDGE`, `RISING_EDGE` or `ANY_EDGE`.