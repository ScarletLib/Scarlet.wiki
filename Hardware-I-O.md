This section explains the architecture implemented by Scarlet to use different communication buses on the BeagleBone Black and Raspberry Pi.

Scarlet essentially gives you two layers of abstraction.

**Layer 1: I/O Systems**  
The first one is (mostly) platform independent I/O, through use of interfaces like `IDigitalOut`, `IAnalogueIn`, and the systems that implement them. This allows you to talk to hardware while allowing your code to be easy to port between different platforms, like between the Raspberry Pi and BeagleBone Black. Other devices that allow for these communications can also be created and used interchangably. For example, the PCA9685 is a external device that has PWM outputs exposed via `IPWMOutput` inheriting objects.

**Layer 2: Components**  
The second layer is component classes. These are completely platform-independent helpers that allow you to talk to a certain kind of device, for example a sensor. These use the Scarlet hardware interfaces mentioned above for you to provide a simple way to communicate with external devices, like sensors, motors, etc. To use these, you do not need to understand or know how the device communicates. Just connect the device, do any relevant hardware setup, provide necessary configuration information, and you can use the devices at a high level. This allows you to quickly implement capabilities into your project.

For example, you'd like to sense temperature. To do this, simply select a sensor from the Supported Sensors list, interface it appropriately, set up the I/O systems (e.g. the I2C bus), then initialize an instance of the sensor using that information. You can now read temperature without ever touching device registers or communication patterns.