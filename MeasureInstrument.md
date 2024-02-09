 `MeasureInstrument` models different meters and weather stations with various sensors that measure distinct phenomena. MetamEnTh establishes relationships between meters and diverse entities, encompassing buildings, floors, rooms, open spaces, and HVAC components. This relationship between meters and other entities enables the measurement of phenomena such as power and energy consumption associated with these entities. Weather stations are essential to measure the outdoor environment conditions surrounding buildings.

## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [WeatherStation](https://github.com/peteryefi/metamenth/blob/main/measure_instruments/weather_station.py)
This class defines weather stations that measure the outdoor environment condition of buildings. 

### Relationships
* `Building` has a **_one-to-many_** relationship with `WeatherStation`. 
* `WeatherStation` also has a **_one-to-many_** relationship with `WeatherData`.

#### Attributes
* `location`: `string`, [what3word](https://what3words.com/) location of the weather station
* `weather_data`: `List[WeatherData]`, a list of weather data recorded for the weather station.

#### Behaviours (Methods)
* `add_weather_data`: adds weather data recordings to the weather station
* `__eq__`: checks if two weather stations are equal based on their UID
* `__str__`: returns a string representation of the weather station

### [Meter](https://github.com/peteryefi/metamenth/blob/main/measure_instruments/meter.py)
`Meter` defines the various meters in different locations and entities of a `Building`. 

#### Relationships
* Spaces of a floor (`AbstractFloorSpace`) have a **_one-to-one_** relationship with `Meter`. 
* A `Building` therefore, can have **_multiple_** `Meter`.
* A `Meter` also has a **_one-to-many_** relationship with `MeterMeasure`.

#### Attributes
* `meter_location`: `string`, the [what3word](https://what3words.com/) location of the meter
* `manufacturer`: `string`, the manufacturer of the meter.
* `measurement_frequency`: `float`, the measurement frequency of the meter.
* `measurement_unit`: `MeasurementUnit`, the measurement unit of the meter data.
* `meter_type`: `MeterType`, the type of the meter.
* `meter_measures`: `List[MeterMeasure]`, a list of measurements recorded by the meter.

#### Behaviours (Methods)
* `add_meter_measure`: adds a measurement for this meter.
* `__eq__`: Checks if two meters are equal based on their UID.
* `__str__`: Returns a formatted string representing the meter.

### [AbstractDataMeasure](https://github.com/peteryefi/metamenth/blob/main/measure_instruments/interfaces/abstract_data_measure.py)
This class defines data that various `Meter` and `Sensor` record. `Meter` and `Sensor` are `AbstractDataMeasure`. 

#### Attributes
* `value`: `float`, the numerical value measured by the meter.
* `timestamp`: `datetime`, the timestamp when the measurement was taken.

#### Behaviours (Methods)
* `__str__()`: Returns a formatted string representing the meter reading.

### [WeatherData](https://github.com/peteryefi/metamenth/blob/main/measure_instruments/weather_data.py)
`WeatherData` defines data recorded by `WeatherStation`.

#### Attributes
* `data`: `AbstractMeasure`, the binary measure (value and unit) of the weather data.
* `timestamp`: `datetime`, the timestamp when the weather data was recorded.

#### Behaviours (Methods)
* `__str__()`: Returns a formatted string representation of the `WeatherData` instance.

### [TriggerHistory](https://github.com/peteryefi/metamenth/blob/main/measure_instruments/trigger_history.py)
`TriggerHistory` defines data recorded when `Actuator` are triggered.

#### Attributes
* `trigger_type`: `TriggerType`, the type of trigger.
* `value`: `float`, the value associated with the trigger (optional).
* `timestamp`: `datetime`, the timestamp when the trigger occurred.

#### Behaviours (Methods)
* `__eq__(self, other)`: Compares two `TriggerHistory` instances for equality based on their UID.






