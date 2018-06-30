**Unfamiliar with I2C? We have a whole [guide](https://github.com/huskyroboticsteam/Scarlet/wiki/General-I2C-Tutorial) on it!**

Scarlet supports I2C usage on the Beaglebone Black and Raspberry Pi, but all I2C busses have the same core methods as required by the `Scarlet.IO.II2CBus` interface (shown below).

### II2CBus Interface Methods: 
* `void Write(byte Address, byte[] Data)`
     - Writes the data supplied to the given device address.
* `void WriteRegister(byte Address, byte Register, byte[] Data)`
     - Writes the data supplied to the register and the given device address.
* `void WriteRegister16(byte Address, byte Register, ushort Data)`
     - Writes the given 16-bit ushort to the register and the given device address. This is used to easily communicate with 16-bit registers.
* `byte[] Read(byte Address, int DataLength)`
     - Reads `DataLength` number of bytes from the given device address.
* `byte[] ReadRegister(byte Address, byte Register, int DataLength)`
     - Reads `DataLength` number of bytes starting at the given register of the device.
* `ushort ReadRegister16(byte Address, byte Register)`
     - Reads 16-bits from the register of the given device. This is used to easily communicate with 16-bit registers.
* `void Dispose()`
     - Used to dispose of the object and free resources when the bus is no longer needed.

***

### Usage on BeagleBone Black

Since we have to deal with the device tree on the BeagleBone, there are a few steps we have to take to initialize an I2C bus.

As described [here](https://github.com/huskyroboticsteam/Scarlet/wiki/Hardware-IO:-BeagleBone-Black), we need to initialize the BeagleBone before using any IO.

`BeagleBone.Initialize(SystemMode.DEFAULT, true);` for example.

Then we will need to set the pins for the I2C bus, check out [this chart](https://github.com/huskyroboticsteam/Scarlet/wiki/Pin-Diagrams#beaglebone-black) for help choosing pins. For example, we will use pins `P9_17` and `P9_26`, which are on I2C Bus number 1. 

_It is important that these pins come from the same bus._

`BBBPinManager.AddMappingsI2C(BBBPin.P9_17, BBBPin.P9_26);`

After adding mappings for all I/O pins you want to use in your program, don't forget to apply the pin settings, see the [same IO guide listed above](https://github.com/huskyroboticsteam/Scarlet/wiki/Hardware-IO:-BeagleBone-Black)
 if this is not clear.

Once that is all set up, we can define the bus as such:

`II2CBus I2C1 = I2CBBB.I2CBus1` (since the pins we defined are on bus number 1)

***

### Usage on Raspberry Pi

Using I2C on the Raspberry Pi is simpler than the BeagleBone because there is not device tree manipulation to worry about, although you do need to make sure your I2C bus is turned on by following this [guide](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial#i2c-on-pi). Other than that initialization is as simple as this:

`II2CBus I2C = new I2CBusPi(BusNum);`

Where `BusNum` (an `int`) is the I2C bus number for your Raspberry Pi (typically this is 1, but some older Pi version use 0, to find out for sure, you can use `i2cdetect`, described in "Tips and Troubleshooting" below).

_Be sure to only construct one I2C bus on the Pi otherwise thread safety goes away_

***

### Tips and Troubleshooting

Here are some handy I2C commands you can run from the command line:

If you don't have these tools, try installing them with: `sudo apt-get install i2c-tools`

* [`i2cdetect`](https://linux.die.net/man/8/i2cdetect)
     - This allows you to detect devices on an I2C bus. This is helpful in finding the Pi's internal I2C bus number. For example: `sudo i2cdetect 1` will try to detect devices on bus 1. If it works, then that's your bus!
* [`i2cdump`](https://linux.die.net/man/8/i2cdump)
     - This allows you to read registers on an I2C device. For example: `i2cdump -r 0x00-0x10 1 0x48 b` gets registers 0x00 to 0x10 from device 0x48 on bus 1 in 8bit mode (replace b with w for 16b mode)
* [`i2cset`](https://linux.die.net/man/8/i2cset)
     - This can be used to set registers on an I2C device.