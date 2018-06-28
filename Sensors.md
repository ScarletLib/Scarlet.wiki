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

| Option | Type | Default | Values | Decription |
|---|---|---|---|---|
`HumidityOversampling` | `BME280.Oversampling` | `OS_1x` | `BME280.Oversampling` enum values | Sets oversampling on temperature measurements, determining capture time. This is used to reduce noise.
`MeasureHumidity` | `bool` | `true` | `true`/`false` | Determines whether humidity measurements are carried out. Turning off unwanted measurements reduces power usage and increases measurement speed.
`PressureOversampling` | `BME280.Oversampling` | `OS_1x` | `BME280.Oversampling` enum values | Sets oversampling on temperature measurements, determining capture time. This is used to reduce noise.
`MeasurePressure` | `bool` | `true` | `true`/`false` | Determines whether pressure measurements are carried out. Turning off unwanted measurements reduces power usage and increases measurement speed.
`TemperatureOversampling` | `BME280.Oversampling` | `OS_1x` | `BME280.Oversampling` enum values | Sets oversampling on temperature measurements, determining capture time. This is used to reduce noise.
`Mode` | `BME280.Mode` | `NORMAL` | `BME280.Mode` enum values | Chooses if the device takes measurements, and in what manner.
`StandbyTime` | `BME280.StandbyTime` | `TIME_500us` | `BME280.Oversampling` enum values | The amount of time to wait between measurements in `NORMAL` mode.
`IIRFilterTimeConstant` | `BME280.FilterCoefficient` | `FILTER_OFF` | `BME280.Oversampling` enum values | How many samples should be averaged for temperature and pressure readings. Used to smooth readings.
`Use3WireSPI` | `bool` | `false` | `true`/`false` | Whether to use 3-wire SPI mode (usually false).

### DataUnit
Like any sensor, the BME280 outputs DataUnit objects using `GetData()`. Here is the format:

| Name | Type | Meaning |
|---|---|---|
`"Temperature"` | `double` | The air temperature, in 0.01 °C increments.
`"Pressure"` | `double` | The air pressure, in 1/256 Pa increments. `double.NaN` if pressure measurements are not taken.
`"Humidity"` | `double` | The air humidity, in 1/1024 %RH increments, from 0.0 to 100.0. `double.NaN` if humidity measurements are not taken.