MetamEnTh Subsystem has two main classes: *BuildingControlSystem* and *Appliance*, with *BuildingControlSystem* having one control system class, *HVACSystem*, in a composition (a whole-part relationship where *BuildingControlSystem* is the whole and *HVACSystem*, the part relationship. This design allows the extension and inclusion of other control systems in MetamEnTh in the future.

<img src="https://github.com/user-attachments/assets/73b5814a-53e8-4785-b918-41695285082d" />




## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [WeatherStation](https://github.com/peteryefi/metamenth/blob/main/measure_instruments/weather_station.py)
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

