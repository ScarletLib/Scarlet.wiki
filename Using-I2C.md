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

### Usage on Raspberry Pi



***

### Usage on BeagleBone Black