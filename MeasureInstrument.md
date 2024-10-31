 `MeasureInstrument` models different meters and weather stations with various sensors that measure distinct phenomena. MetamEnTh establishes relationships between meters and diverse entities, encompassing buildings, floors, rooms, open spaces, and HVAC components. This relationship between meters and other entities enables the measurement of phenomena such as power and energy consumption associated with these entities. Weather stations are essential to measure the outdoor environment conditions surrounding buildings.

## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [WeatherStation](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/weather_station.py)
This class defines weather stations that measure the outdoor environment condition of buildings. 
#### Parent Class
None

#### Relationships
* `Building` has a **_one-to-many_** relationship with `WeatherStation`. 
* `WeatherStation` also has a **_one-to-many_** relationship with `WeatherData`.

#### Attributes
* `name`: `string`, the unique name of the weather station
* `location`: `string`, [what3word](https://what3words.com/) location of the weather station
* `weather_data`: `List[WeatherData]`, a list of weather data recorded for the weather station.

#### Behaviours (Methods)
* `add_weather_data(List[WeatherData])`: adds weather data recordings to the weather station
* `get_weather_data(search_terms: Dict) -> [WeatherData]`: search for weather data based on attributes and their values
* `get_weather_data_by_date(from_timestamp: str, to_timestamp: str = None) -> [WeatherData]`: fetches weather data between (inclusive) _from_timestamp_ to _to_timestamp_. If _to_timestamp_ is not provided, it searches weather data from _from_timestamp_ to the last data point available.

### [Meter](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/meter.py)
`Meter` defines the various meters in different locations and entities of a `Building`. 

#### Parent Class
[AbstractReader](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/interfaces/abstract_reader.py)

#### Relationships
* Spaces of a floor (`AbstractFloorSpace`) have a **_one-to-one_** relationship with `Meter`. 
* A `Building` can have **_multiple_** `Meter`.
* A `Meter` also has a **_one-to-many_** relationship with `MeterMeasure`.

#### Attributes
* `meter_location`: `string`, the [what3word](https://what3words.com/) location of the meter
* `manufacturer`: `string`, the manufacturer of the meter.
* `measurement_frequency`: `float`, the measurement frequency of the meter.
* `measurement_unit`: `MeasurementUnit`, the measurement unit of the meter data.
* `meter_type`: `MeterType`, the type of the meter.
* `measure_mode`: `MeterMeasureMode`, how data is measured by the meter e.g., manual or automatic
* `data_accumulated`: `bool` (default is False), indicates if meter data is aggregated over a period
* `accumulation_frequency`: `MeterAccumulationFreqency`, indicates the period over which meter data is accumulated. This field is optional if `data_accumulated` is set to _False_.
* `meter_measures`: `List[MeterMeasure]`, a list of measurements recorded by the meter.

#### Behaviours (Methods)
* `add_meter_measure(meter_measure: MeterMeasure)`: adds a measurement for this meter.
* `get_meter_measures(self, search_terms: Dict = None) -> [MeterMeasure]`: searches meter data based on attributes and their values.
* `get_meter_measure_by_date(from_timestamp: str, to_timestamp: str = None) ->[MeterMeasure]`: fetches meter data between (inclusive) _from_timestamp_ to _to_timestamp_. If _to_timestamp_ is not provided, it searches meter data from _from_timestamp_ to the last data point available.

### [MeterMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/meter_measure.py)
`MeterMeasure` defines data recorded by meters in a building.

#### Parent Class
[AbstractDataMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/interfaces/abstract_data_measure.py)

### Relationships
* `Meter` has a **_one-to-many_** relationship with `MeterMeasure`.
 
#### Attributes
Same as `AbstractDataMeasure`. 

#### Behaviours (Methods)
None

### [AbstractDataMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/interfaces/abstract_data_measure.py)
This class defines data that various `Meter` and `Sensor` record. [MeterMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/meter_measure.py) and [SensorData](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/sensor_data.py) are `AbstractDataMeasure`. 

#### Parent Class
None

#### Relationships
None

#### Attributes
* `value`: `float`, the numerical value measured by the meter.
* `timestamp`: `datetime`, the timestamp when the measurement was taken.
* `measurement_type`: the type of the measurement, e.g., electricity consumption

#### Behaviours (Methods)
None

### [WeatherData](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/weather_data.py)
`WeatherData` defines data recorded by `WeatherStation`.

#### Parent Class
None

#### Relationships
* `WeatherStation` has a **_one-to-many_** relationship with `WeatherData`. 

#### Attributes
* `data`: `AbstractMeasure`, the binary measure (value and unit) of the weather data.
* `timestamp`: `datetime`, the timestamp when the weather data was recorded.

#### Behaviours (Methods)
None

### [TriggerHistory](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/trigger_history.py)
`TriggerHistory` defines data recorded when `Actuator` is triggered.

#### Parent Class
[AbstractDataMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/interfaces/abstract_data_measure.py)

### Relationships
* `Actuator` has a **_one-to-many_** relationship with `TriggerHistory`.
 
#### Attributes
* `trigger_type`: `TriggerType`, the type of trigger.
* `value`: `float` (optional), the value associated with the trigger.
* `timestamp`: `datetime`, the timestamp when the trigger occurred.

#### Behaviours (Methods)
None

### [SensorData](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/sensor_data.py)
`SensorData` defines data recorded for a `Sensor` in a built environment.

#### Parent Class
[AbstractDataMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/interfaces/abstract_data_measure.py)

### Relationships
* `Sensor` has a **_one-to-many_** relationship with `SensorData`.
 
#### Attributes
Same as `AbstractDataMeasure`.

#### Behaviours (Methods)
None

### [DamperPosition](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/damper_position.py)
`DamperPosition` defines data recorded for the position of `Damper`.

#### Parent Class
[AbstractDataMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/measure_instruments/interfaces/abstract_data_measure.py)

### Relationships
* `Damper` has a **_one-to-many_** relationship with `DamperPosition`.
 
#### Attributes
Same as `AbstractDataMeasure`.

#### Behaviours (Methods)
None




