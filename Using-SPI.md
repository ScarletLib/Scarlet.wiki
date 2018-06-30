**Unfamiliar with SPI? We have a whole [guide](https://github.com/huskyroboticsteam/Scarlet/wiki/General-SPI-Tutorial) on it**

Scarlet supports SPI usage on the Beaglebone Black and Raspberry Pi, but all SPI busses have the same core methods as required by the `Scarlet.IO.ISPIBus` interface (shown below).

### ISPIBus Interface Methods

* `byte[] Write(IDigitalOut DeviceSelect, byte[] Data, int DataLength)`
     - Writes (and simultaneously reads) given data (and Data Length) on the SPI bus using the `DeviceSelect` digital output as the chip/device select. 
* `void Dispose()`
     - Used to dispose of the object and free resources when the bus is no longer needed.


***

### Usage on Beaglebone Black

Since we have to deal with the device tree on the BeagleBone, there are a few steps we have to take to initialize an SPI bus.

As described [here](https://github.com/huskyroboticsteam/Scarlet/wiki/Hardware-IO:-BeagleBone-Black), we need to initialize the BeagleBone before using any IO.

`BeagleBone.Initialize(SystemMode.DEFAULT, true);` for example.

Then we will need to set the pins for the SPI bus, check out [this chart](https://github.com/huskyroboticsteam/Scarlet/wiki/Pin-Diagrams#beaglebone-black) for help choosing pins. For example, we will use pins P9_21 for MISO, P9_22 as clock, and no pin (`BBBPin.NONE`) for MOSI.

_It is important that these pins come from the same bus._

`BBBPinManager.AddMappingsSPI(BBBPin.P9_31, BBBPin.NONE, BBBPin.P9_22);`

After adding mappings for all I/O pins you want to use in your program, don't forget to apply the pin settings, see the [same IO guide listed above](https://github.com/huskyroboticsteam/Scarlet/wiki/Hardware-IO:-BeagleBone-Black) if this is not clear.

Once that is all set up, we can define the bus as such:

`ISPIBus SPI0 = SPIBBB.SPIBus0;` (since the pins we defined are on bus number 0)

After we define the bus, we must define a chip select (which can be any GPIO pin on the Beaglebone) by adding the mapping, then creating the GPIO object:

`BBBPinManager.AddMappingSPI_CS(BBBPin.P9_12);`

`IDigitalOut DeviceSelect = new DigitalOutBBB(BBBPin.P9_12);`

Now you have the required setup to use the SPI busses provided by the Beaglebone!

***

### Usage on Raspberry Pi

Usage on Raspberry Pi is very simple compared to the Beaglebone.

[... to be continued]