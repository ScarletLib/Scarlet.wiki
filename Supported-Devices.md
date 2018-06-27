Scarlet supports a wide variety of devices and hardware, and is continually expanding.

**Platforms:**
- Windows PC (Tested on Windows 10)
- macOS (Minimally tested)
- Linux PC (Tested on Ubuntu)
- Raspberry Pi (Tested on Raspbian)
- BeagleBone Black (Only works on OS version 8.7, tested on "armhf-2017-03-19")

Probably other platforms that can run .NET or Mono


**Motor Controllers:**

| Name | Status | Interfaces | Motor Type | Specs |
|---|---|---|---|---|
[Talon SR](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Motors/TalonMC.cs) | Fully Supported | PWM Output, 333Hz | Brushed | 6-28V DC, 40A continuous (60A with fan), 100A peak, 15KHz switching
[Cytron MD30C](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Motors/CytronMD30C.cs) | Fully Supported | PWM Output, 5-20kHz AND Digital Output | Brushed | 5-25VDC, 30A continuous, 80A peak
[VESC](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Motors/VESC.cs) | Partially Supported | CAN OR UART | Brushless? | 8-60VDC, 50A continuous, 250A peak |

**Sensors:**

| Name | Type | Status | Interfaces | Specs |
|---|---|---|---|---|
[BME280](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/BME280.cs) | Temperature, Pressure, Humidity | Fully Supported | I2C OR SPI | [Datasheet Link](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280_DS001-12.pdf)
[BNO055](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/BNO055.cs) | Absolute Orientation | Partially Supported | I2C | [Datasheet Link](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST_BNO055_DS000_14.pdf)
[INA226](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/INA226.cs) | DC Current Sensor | Fully Supported | I2C | [Datasheet Link](http://www.ti.com/lit/ds/symlink/ina226.pdf)
[LS7366R](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/LS7366R.cs) | Encoder Counter | Beta | SPI | [Datasheet Link](https://cdn.usdigital.com/assets/general/LS7366R.pdf)
TODO: Complete list

**Inputs:**

**Outputs:**

