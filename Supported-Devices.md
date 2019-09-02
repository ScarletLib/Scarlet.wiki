Scarlet supports a wide variety of devices and hardware, and is continually expanding.

**Platforms:**
- Windows PC (Tested on Windows 10)
- macOS (Minimally tested)
- Linux PC (Tested on Ubuntu)
- Raspberry Pi (Tested on Raspbian)
- BeagleBone Black (Only works on OS version 8.7, tested on "armhf-2017-03-19")
- Nvidia Jetson TX1/TX2 (Tested on Ubuntu)
- Probably other platforms that can run .NET or Mono


**Motor Controllers:**

| Name | Status* | Interfaces | Motor Type | Specs |
|---|---|---|---|---|
[Talon SR](https://github.com/ScarletLib/Scarlet/blob/master/Components/Motors/TalonMC.cs) | Fully Supported | PWM Output, 333Hz | Brushed | 6-28VDC, 40A continuous (60A with fan), 100A peak, 15KHz switching
[Cytron MD30C](https://github.com/ScarletLib/Scarlet/blob/master/Components/Motors/CytronMD30C.cs) | Fully Supported | PWM Output, 5-20kHz AND Digital Output | Brushed | 5-25VDC, 30A continuous, 80A peak
[VESC](https://github.com/ScarletLib/Scarlet/blob/master/Components/Motors/VESC.cs) | Partially Supported | CAN OR UART | Brushless<br>Brushed | 8-60VDC, 50A continuous, 250A peak |
[Pololu HPMD G2](https://github.com/ScarletLib/Scarlet/blob/master/Components/Motors/PololuHPMDG2.cs) | Fully Supported | PWM Output AND Digital Output(s) | Brushed | Up to 24VDC, up to 25A (depends on model) |

**Sensors:**

| Name | Type | Status* | Interfaces | Specs |
|---|---|---|---|---|
[BME280](https://github.com/ScarletLib/Scarlet/wiki/Sensors#bme280) | Temperature, Pressure, Humidity | Fully Supported | I2C OR SPI | [Datasheet Link](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280_DS001-12.pdf)
[BNO055](https://github.com/ScarletLib/Scarlet/wiki/Sensors#bno055) | Absolute Orientation | Partially Supported | I2C | [Datasheet Link](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST_BNO055_DS000_14.pdf)
[HX711](https://github.com/ScarletLib/Scarlet/wiki/Sensors#hx711) | Load Cell Amplifier | Fully Supported | Digital Out + Digital In | [Datasheet Link](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf)
[INA226](https://github.com/ScarletLib/Scarlet/wiki/Sensors#ina226) | DC Current Sensor | Fully Supported | I2C | [Datasheet Link](http://www.ti.com/lit/ds/symlink/ina226.pdf)
[LS7366R](https://github.com/ScarletLib/Scarlet/wiki/Sensors#ls7366r) | Encoder Counter | Supported | SPI | [Datasheet Link](https://cdn.usdigital.com/assets/general/LS7366R.pdf)
[MAX31855](https://github.com/ScarletLib/Scarlet/wiki/Sensors#max31855) | Thermocouple Interface | Fully Supported | SPI | [Datasheet Link](https://datasheets.maximintegrated.com/en/ds/MAX31855.pdf)
[MPU6050](https://github.com/ScarletLib/Scarlet/wiki/Sensors#mpu6050) | Accelerometer, Gyroscope | Untested | I2C | [Datasheet Link](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
[MQ135](https://github.com/ScarletLib/Scarlet/wiki/Sensors#mq135) | Air Pollution | Partially Supported | Analogue | [Datasheet Link](https://www.olimex.com/Products/Components/Sensors/SNS-MQ135/resources/SNS-MQ135.pdf)
[MTK3339](https://github.com/ScarletLib/Scarlet/wiki/Sensors#mtk3339) | GPS Receiver | Minimally Supported | UART | [Datasheet Link](https://cdn-shop.adafruit.com/datasheets/GlobalTop-FGPMMOPA6H-Datasheet-V0A.pdf)
[VEML6070](https://github.com/ScarletLib/Scarlet/wiki/Sensors#veml6070) | UV-A Light | Fully Supported | I2C | [Datasheet Link](http://www.vishay.com/docs/84277/veml6070.pdf)
[VH400](https://github.com/ScarletLib/Scarlet/wiki/Sensors#vh400) | Soil Moisture | Fully Supported | Analogue | [Info Page](http://vegetronix.com/Products/VH400/)
[VL53L0X](https://github.com/ScarletLib/Scarlet/wiki/Sensors#vl53l0x) | Distance (Laser-Based) | Partially Supported | I2C | [Datasheet Link](https://www.st.com/resource/en/datasheet/vl53l0x.pdf)

**Inputs:**

| Name | Input Type | Status* | Interfaces | Specs |
|---|---|---|---|---|
[TLV2544](https://github.com/ScarletLib/Scarlet/blob/master/Components/Inputs/TLV2544.cs) | Analogue (ADC) | Partially Supported | SPI | 200kSa/s, 4 channel, 12 bit, [Datasheet Link](http://www.ti.com/lit/ds/symlink/tlv2544.pdf)

**Outputs:**

| Name | Output Type | Status* | Interfaces | Specs |
|---|---|---|---|---|
[LTC6992](https://github.com/ScarletLib/Scarlet/blob/master/Components/Outputs/LTC6992.cs) | PWM | Fully Supported | Analogue | 3.81Hz-1MHz, Resolution set by DAC, [Datasheet Link](https://www.analog.com/media/en/technical-documentation/data-sheets/69921234fc.pdf)
[MAX5713-5715](https://github.com/ScarletLib/Scarlet/blob/master/Components/Outputs/MAX571x.cs) | Analogue (DAC) | Fully Supported | SPI | 8-12 bit, 4 channel, internal reference [Datasheet Link](https://datasheets.maximintegrated.com/en/ds/MAX5713-MAX5715.pdf)
[PCA9685](https://github.com/ScarletLib/Scarlet/blob/master/Components/Outputs/PCA9685.cs) | PWM | Partially Supported | I2C | 24-1526Hz, 16 channel, 12 bit, [Datasheet Link](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)

**Interfaces:** (Bidirectional)

| Name | Type | Status* | Interfaces | Specs |
|---|---|---|---|---|
[PCA9535E](https://github.com/ScarletLib/Scarlet/blob/master/Components/Interfaces/PCA9535E.cs) | Digital I/O | Fully Supported | I2C | 16 channel, individually configurable I/O, interrupts, [Datasheet Link](https://www.onsemi.com/pub/Collateral/PCA9535E-D.PDF)

**Generic Devices:**

| Device | Interface Used |
|---|---|
[Limit Switch](https://github.com/ScarletLib/Scarlet/blob/master/Components/Sensors/LimitSwitch.cs) | `IDigitalIn` with `IInterruptSource` capability
[Potentiometer](https://github.com/ScarletLib/Scarlet/blob/master/Components/Sensors/Potentiometer.cs) | `IAnalogueIn`
[RGB LED](https://github.com/ScarletLib/Scarlet/blob/master/Components/Outputs/RGBLED.cs) | 3x `IPWMOutput`


***Notes about Status:**
- Fully Supported: All relevant device capabilities can be used.
- Supported: Relevant device capabilities for most applications supported, but some specific capabilities may not work.
- Partially Supported: Some device capabilities can be used.
- Minimally Supported: Most basic device capabilities can be used.