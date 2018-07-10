**Unfamiliar with PWM? We have a whole [guide](https://github.com/huskyroboticsteam/Scarlet/wiki/General-PWM-Tutorial) on it!**

Scarlet supports PWM usage on the Beaglebone Black (but not the Raspberry Pi yet), but all PWM outputs have the same core methods as required by the `Scarlet.IO.IPWMOutput` interface (shown below).

### IPWMOutput Interface Methods:
* `void SetFrequency(float Frequency)`
  * Sets the PWM output's frequency, in Hz.
* `void SetOutput(float DutyCycle)`
  * Sets the output duty cycle. `DutyCycle` is expected to be between 0.0 and 1.0.
* `void SetDelay(float ClockDelay)`
  * Sets the delay of the output signal. This can be useful if multiple signals are expected to time-correlate in a certain way. Not all platforms/outputs support this, and those that don't will mention it in their method comment, and simply ignore this. Input is expected to be between 0.0 and 1.0, as a percentage of the clock cycle.
* `void SetEnabled(bool Enable)`
  * Whether the PWM output is currently active. Think of this like a hardware switch on the output, when disabled then enabled, state (frequency, duty cycle, etc) is kept.
* `void Dispose()`
  * Cleans up resources for others' use.

---

## Usage on BeagleBone Black
⚠️ Note the limitations of the PWM system explained at the bottom of the [BBB Pin Diagram](https://github.com/huskyroboticsteam/Scarlet/wiki/Pin-Diagrams#pwm). This will likely govern how you connect and operate your PWM-accepting devices on the BBB.

To begin, add a device tree mapping addition call with your other similar lines:
```C#
BBBPinManager.AddMappingPWM(BBBPin Pin)
```

For example, I want to use output 1_A on P9_14. To do this, I'd call:
```C#
BBBPinManager.AddMappingPWM(BBBPin.P9_14);
```

Now, unlike some other systems, the `IPWMOutput` objects are created for you when you call `BBBPinManager.ApplyPinSettings`, so we simply access our desired output like this:
```C#
IPWMOutput OutA = PWMBBB.PWMDevice1.OutputA;
```

We can now edit our output's parameters, then start outputting, like this:
```C#
PWMBBB.PWMDevice1.SetFrequency(5000);
OutA.SetFrequency(5000); // Note that these two lines are the same. The frequency is shared between both outputs on a device.

OutA.SetOutput(0.45F);
OutA.SetEnabled(true);
```
There should now be a 45% duty cycle, 5kHz PWM signal on P9_14.