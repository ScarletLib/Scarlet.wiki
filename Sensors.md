Tip: Quickly find and jump to sensors from the [Supported Devices](https://github.com/huskyroboticsteam/Scarlet/wiki/Supported-Devices) page.

## BME280

The BME280 is a high-accuracy air temperature, humidity, and pressure sensor. It uses the I2C or SPI protocols, and is fully supported in Scarlet.

Create an instance using either of the two constructors:  
```C#
new BME280(II2CBus I2CBus, byte DeviceAddress)
new BME280(ISPIBus SPIBus, IDigitalOut ChipSelect)
```

Now, you'll need to apply a configuration:  
```C#
MyBME.Configure();
```

You can also create a custom configuration, and apply that instead:  
```C#
BME280.Config MyConfig = BME280.DefaultConfig;
MyConfig.MeasureHumidity = false;
MyBME.Configure(MyConfig);
```

Then, as with any other sensor, call `UpdateState()`, and then get the readings from the `Temperature`, `Humidity`, and `Pressure` properties as needed.

Here are the options that you can configure:  

| Option | Default | Values | Decription |
|---|---|---|---|
`HumidityOversampling` | `OS_1x` | `BME280.Oversampling` enum values | Sets oversampling on temperature measurements, determining capture time. This is used to reduce noise.
`MeasureHumidity` | `true` | `true`/`false` | Determines whether humidity measurements are carried out. Turning off unwanted measurements reduces power usage and increases measurement speed.
`PressureOversampling` | `OS_1x` | `BME280.Oversampling` enum values | Sets oversampling on temperature measurements, determining capture time. This is used to reduce noise.
`MeasurePressure` | `true` | `true`/`false` | Determines whether pressure measurements are carried out. Turning off unwanted measurements reduces power usage and increases measurement speed.
`TemperatureOversampling` | `OS_1x` | `BME280.Oversampling` enum values | Sets oversampling on temperature measurements, determining capture time. This is used to reduce noise.
`Mode` | `NORMAL` | `BME280.Mode` enum values | Chooses if the device takes measurements, and in what manner.
`StandbyTime` | `TIME_500us` | `BME280.Oversampling` enum values | The amount of time to wait between measurements in `NORMAL` mode.
`IIRFilterTimeConstant` | `FILTER_OFF` | `BME280.Oversampling` enum values | How many samples should be averaged for temperature and pressure readings. Used to smooth readings.
`Use3WireSPI` | `false` | `true`/`false` | Whether to use 3-wire SPI mode (usually false).

Note that temperature measurement cannot be disabled, as it is required for the other two measurements to work.

### DataUnit
Like any sensor, the BME280 outputs DataUnit objects using `GetData()`. Here is the format:

| Name | Type | Meaning |
|---|---|---|
`"Temperature"` | `double` | The air temperature, in 0.01 °C increments.
`"Pressure"` | `double` | The air pressure, in 1/256 Pa increments. `double.NaN` if pressure measurements are not taken.
`"Humidity"` | `double` | The air humidity, in 1/1024 %RH increments, from 0.0 to 100.0. `double.NaN` if humidity measurements are not taken.

---

## BNO055  
Documentation to be added.

### DataUnit
Like any sensor, the BNO055 outputs DataUnit objects using `GetData()`. Here is the format:

| Name | Type | Meaning |
|---|---|---|
`"X"` | `float` | Depends on vector mode
`"Y"` | `float` | Depends on vector mode
`"Z"` | `float` | Depends on vector mode

---
## INA226
Documentation to be added.

### DataUnit
Like any sensor, the INA226 outputs DataUnit objects using `GetData()`. Here is the format:

| Name | Type | Meaning |
|---|---|---|
`"BusVoltage"` | `double` | The voltage at the bus line (the supply voltage for high-side sensing)
`"ShuntVoltage"` | `double` | The voltage across the shunt resistor
`"Current"` | `double` | The calculated current going through the shunt resistor
`"Power"` | `double` | The calculated power being drawn by the load

---
## LS7366R
Documentation to be added.

### DataUnit
Like any sensor, the LS7366R outputs DataUnit objects using `GetData()`. Here is the format:

| Name | Type | Meaning |
|---|---|---|
`"Count"` | `int` | The current diffferential encoder step count since the sensor began reading

---
## MAX31855

---
## MPU6050

---
## MQ135

---
## MTK3339

---
## VEML6070

---
## VH400

---