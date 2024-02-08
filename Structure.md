The **Structure** of MetamEnTh consists of spatial entities such as `Building`, `Floor`, `Room`, `OpenSpace`, 
and the relationships they have with themselves and with other entities. These entities are relevant to recording 
the spatial locations of other entities (like `Appliance`, `BuildingControlSystem`, `Sensor`, and `Actuator`) 
and for tracking occupancy within the buildings.

<img src="https://github.com/peteryefi/metamenth/assets/8558517/504ea53e-2003-42d8-98d6-eb7c5241cfd7" alt="metamenth-Structure-v2" width="700" height="750">

Figure 1.0: MetamEnTh Structure, showing the various classes and their relationships


## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify them
### [Building](https://github.com/peteryefi/metamenth/blob/main/structure/building.py)
The building class models different kinds of buildings with the following attributes and behaviours (methods):
#### Attributes
* `construction_year`: `integer`, the year of construction of the building
* `height`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., meters) for the height of the building
* `floor_area`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., meters) for the floor area of the building
* `internal_mass`: `AbstractMeasure`, consisting of a value and unit of measurement for internal mass
* `address`: `Address`, a class that defines the address of a building with additional attributes
* `building_type`: `BuildingType`, a list (enumeration) of possible values of building types
* `schedules`: `List[OperationalSchedule] (optional)`, a list of operational schedules (class with additional attributes) for the building
* `envelope`: `Envelope (optional)`, a class with additional attributes that define the envelope of a building
* `floors`: `List[Floor]`, a list of floors (a class with additional attributes) of a building
* `meters`: `List[Meter] (optional)`, a list of meters (a class with additional attributes) in a building
* `weather_stations`: `List[WeatherStation] (optional)`, a list of weather stations (a class with additional attributes) a building has
* `zones`: `List[Zone] (optional)`, a list of various zones (a class with additional attributes) in a building

#### Behaviours (Methods)
* `add_weather_station`: adds a weather station to the building
* `remove_weather_station`: removes a weather station from the building
* `add_meter`:  adds a meter to the building
* `remove_meter`: removes a meter from the building
* `add_schedule`:  adds an operational schedule to the building
* `remove_schedule`: removes an operational schedule from the building
* `add_floor`: adds a floor to the building
* `remove_floor`: removes a floor from the building
* `get_floor_by_uid`: searches for a floor by its unique identifier
* `get_floors`: search for floors based on attribute values, e.g., {'number':2, 'floor_type': `FloorType.REGULAR`}

### [AbstractSpace](https://github.com/peteryefi/metamenth/blob/main/structure/interfaces/abstract_space.py)
This abstract class defines attributes and methods that are common to all space entities: floors, rooms and open spaces.

#### Attributes
* `area`: `AbstractMeasure`, a value and measurement unit for the area of the space
* `location`: `str (optional)`, [what3word](https://what3words.com/) location of the space
* `zones`: `List[Zone] (optional)`, a list of zones (a class with additional attributes) associated with the space
* `schedules`: `List[OperationalSchedule] (optional)`, a list of operational schedules for the space

#### Behaviours (Methods)
* `add_zone`: adds a zone to the space.
* `remove_zone`: removes a zone from the space.
* `add_schedule`: adds an operational schedule to the space.
* `remove_schedule`: removes an operational schedule from the space.