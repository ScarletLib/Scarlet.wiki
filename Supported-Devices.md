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
[MAX31855](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/MAX31855.cs) | Thermocouple Interface | Fully Supported | SPI | [Datasheet Link](https://datasheets.maximintegrated.com/en/ds/MAX31855.pdf)
[MPU6050](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/MPU6050.cs) | Accelerometer, Gyroscope | Untested | I2C | [Datasheet Link](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
[MQ135](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/MQ135.cs) | Air Pollution | Partially Supported | Analogue | [Datasheet Link](https://www.olimex.com/Products/Components/Sensors/SNS-MQ135/resources/SNS-MQ135.pdf)
[MTK3339](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/MTK3339.cs) | GPS Receiver | Minimally Supported | UART | [Datasheet Link](https://cdn-shop.adafruit.com/datasheets/GlobalTop-FGPMMOPA6H-Datasheet-V0A.pdf)
[VEML6070](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/VEML6070.cs) | UV-A Light | Fully Supported | I2C | [Datasheet Link](http://www.vishay.com/docs/84277/veml6070.pdf)
[VH400](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/VH400.cs) | Soil Moisture | Fully Supported | Analogue | [Info Page](http://vegetronix.com/Products/VH400/)

**Inputs:**

| Name | Type | Status | Interfaces | Specs |
|---|---|---|---|---|
[TLV2544](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Inputs/TLV2544.cs) | ADC | Partially Supported | SPI | 200kSa/s, 4 channel, 12 bit, [Datasheet Link](http://www.ti.com/lit/ds/symlink/tlv2544.pdf)

**Outputs:**

| Name | Type | Status | Interfaces | Specs |
|---|---|---|---|---|
[PCA9685](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Outputs/PCA9685.cs) | PWM | Partially Supported | I2C | 24-1526Hz, 16 channel, 12 bit, [Datasheet Link](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)

**Generic Devices:**

| Device | Interface Used |
|---|---|
[Limit Switch](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/LimitSwitch.cs) | `IDigitalIn` with `IInterruptSource` capability
[Potentiometer](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Sensors/Potentiometer.cs) | `IAnalogueIn`
[RGB LED](https://github.com/huskyroboticsteam/Scarlet/blob/master/Components/Outputs/RGBLED.cs) | 3x `IPWMOutput`