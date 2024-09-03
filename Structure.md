The **Structure** of MetamEnTh consists of spatial entities such as `Building`, `Floor`, `Room`, `OpenSpace`, 
and the relationships they have with themselves and with other entities. These entities are relevant to recording 
the spatial locations of other entities (like `Appliance`, `BuildingControlSystem`, `Sensor`, and `Actuator`) 
and for tracking occupancy within the buildings.

<img src="https://github.com/peteryefi/metamenth/assets/8558517/504ea53e-2003-42d8-98d6-eb7c5241cfd7" alt="MetamEnTh Structure" width="700" height="750">

Figure 1.0: MetamEnTh Structure, showing the various classes and their relationships

<img src="https://github.com/user-attachments/assets/e45c5f6c-e341-4d4a-b625-6ed513f6a149" alt="MetamEnTh Structure Behaviour">

Figure 2.0: MetamEnTh Structure, showing the methods (behaviours) of various classes


## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [Building](https://github.com/peteryefi/metamenth/blob/main/structure/building.py)
The building class models different kinds of buildings with the following attributes and behaviours (methods).

### Parent class
None

### Relationships
* `Building` has **_one-to-many_** relationship with `WeatherStation`.
* `Building` has **_one-to-one_** relationship with `SchedulableEntity`.
* `Building` has **_one-to-many_** relationship with `Floor` and must have at least one `Floor`.
* `Building` has **_one-to-many_** relationship with `Meter`.
* `Building` has **_one-to-many_** relationship with `Zone`.
* `Building` has **_one-to-one_** relationship with `Address`.
* `Building` has **_one-to-one_** relationship with `Envelope`.
* `Building` has **_one-to-many_** relationship with `BuildingControlSystem`.

#### Attributes
* `construction_year`: `integer`, the year of construction of the building
* `height`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., meters) for the height of the building
* `floor_area`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., meters) for the floor area of the building
* `internal_mass`: `AbstractMeasure`, consisting of a value and unit of measurement for internal mass
* `address`: `Address`, a class that defines the address of a building with additional attributes
* `building_type`: `BuildingType`, a list (enumeration) of possible values of building types
* `schedulable_entity`: `SchedulableEntity (optional)`, an object that models the operational schedules of a building
* `envelope`: `Envelope (optional)`, a class with additional attributes that define the envelope of a building
* `floors`: `List[Floor]`, a list of floors (a class with additional attributes) of a building
* `meters`: `List[Meter] (optional)`, a list of meters (a class with additional attributes) in a building
* `weather_stations`: `List[WeatherStation] (optional)`, a list of weather stations (a class with additional attributes) a building has
* `zones`: `List[Zone] (optional)`, a list of various zones (a class with additional attributes) in the building
* `control_systems`: `List[BuildingControlSystem]` a list of control systems that the building have
* `track_state`: `bool (default is False)`, if set to true, keep tracks of value changes for building instance attributes


#### Behaviours (Methods)
* `add_weather_station(weather_station: WeatherStation)`: adds a weather station to the building
* `remove_weather_station(weather_station: WeatherStation)`: removes a weather station from the building
* `add_meter(meter: AbstractReader)`:  adds a meter to the building
* `remove_meter(meter: AbstractReader)`: removes a meter from the building
* `add_floors(floors: List[Floor])`: adds a floor to the building
* `remove_floor(floor: Floor)`: removes a floor from the building
* `get_floor_by_uid(uid: str) -> Floor`: searches for a floor by its unique identifier
* `get_floor_by_number(floor_number: int) -> Floor`: searches for a floor by its floor number
* `get_floors(search_terms: Dict) -> [Floors]`: search for floors based on attribute values, e.g., {'number':2, 'floor_type': `FloorType.REGULAR`}
* `get_weather_station_by_name(name: str) -> WeatherStation`: searches for a weather station by name
* `get_weather_station_by_uid(uid: str) -> WeatherStation`: searches for a weather station by its unique identifier
* `get_weather_stations(search_terms: Dict) -> [WeatherStation]`: searches for weather stations based on attribute values, e.g., {'name': 'WS 1'}
* `get_meter_by_uid(uid: str) -> AbstractReader`: searches for a meter by its unique identifier
* `get_meter_by_type(meter_type: MeterType) -> [AbstractReader]`: searches for meters based on the `meter_type` attribute
* `get_meters(search_terms: Dict) -> [AbstractReader]`: searches for meters based on all meter attribute values, e.g., {'meter_type': MeterType.ELECTRICITY}
* `get_zone_by_name(name: str) -> Zone`: searches for zone in a building given the name of the zone
* `get_zone_by_uid(uid: str) -> Zone`: searches for zone in a building given the unique identifier of the zone
* `get_zones(search_terms: Dict) -> Zone`: searches for zone in a building based on all zone attribute values, e.g., {'zone_type': ZoneType.HVAC}
* `add_room(floor_uid: str, name: str, area: AbstractMeasure, room_type: RoomType, location: str)`: adds a room to a building floor
* `add_open_space(floor_uid: str, name: str, area: AbstractMeasure, space_type: OpenSpaceType, location: str)`: adds an open space to a building floor


### [Envelope](https://github.com/peteryefi/metamenth/blob/main/structure/envelope.py)
This class defines a building's outer (and inner) covering with multiple `Covers`. 

### Relationships
An `Envelope` has a **_one-to-many_** relationship with `Cover`.

#### Attributes
* `covers`: `List[Cover]`, a list of covers (e.g., wall, roof) associated with the building.

#### Behaviours (Methods)
* `add_cover`: adds a cover to the building
* `get_covers_by_uid`: retrieves a cover by its unique identifier
* `get_covers`: retrieves covers based on specified attributes and their values

### [Cover](https://github.com/peteryefi/metamenth/blob/main/structure/cover.py)
This class defines the cover that makes up the envelope of a building.

### Relationships
A `Cover` has a **_one-to-many_** relationship with `Layer`. 

#### Attributes
* `cover_type`: `CoverType`, the type of building cover
* `layers`: `List[Layer]`, a list of layers (e.g., external wall) in the building cover

#### Behaviours (Methods)
* `add_layer`: adds a layer (e.g., external wall) to the building cover
* `get_layer_by_uid`: retrieves a layer by its unique identifier
* `get_layers`: retrieves layers based on specified attributes and their values

### [Layer](https://github.com/peteryefi/metamenth/blob/main/structure/layer.py)
This class defines a layer in the cover of a building.

### Relationships
A `Layer` has a **_one-to-one_** relationship with `Material`.

#### Attributes
* `height`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., cm) for the height of the layer
* `length`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., cm) for the length of the layer
* `thickness`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., cm) for the thickness of the layer
* `material`: `Material`, the material that makes up the layer
* `has_vapour_barrier`: `bool`, indicates whether the layer has a vapour barrier
* `has_air_barrier`: `bool`, indicates whether the layer has an air barrier

#### Behaviours (Methods)
* No specific methods provided.

### [Material](https://github.com/peteryefi/metamenth/blob/main/structure/material.py)
The `Material` class defines the material a layer in a building cover is made up of.

#### Attributes
* `description`: `string`, a description of the material
* `material_type`: `MaterialType`, the type of material
* `density`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., kg/m^3) for the density of the material
* `heat_capacity`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., J/kg·K) for the heat capacity of the material
* `thermal_transmittance`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., W/m^2·K) for the thermal transmittance of the material
* `thermal_resistance`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., m^2·K/W) for the thermal resistance of the material
* `solar_heat_gain_coefficient`: `float`, the solar heat gain coefficient of the material

#### Behaviours (Methods)
* No specific methods provided.


### [AbstractSpace](https://github.com/peteryefi/metamenth/blob/main/structure/interfaces/abstract_space.py)
This abstract class defines attributes and methods common to all space entities: `Floor`, `Room` and `OpenSpace`. 

### Relationships
* All `AbstractSpace` have **_one-to-many_** relationships with `Zone` and `OperationalSchedule`. 

#### Attributes
* `area`: `AbstractMeasure`, a value and measurement unit for the area of the space
* `location`: `str (optional)`, [what word](https://what3words.com/) location of the space
* `zones`: `List[Zone] (optional)`, a list of zones (a class with additional attributes) associated with the space
* `schedules`: `List[OperationalSchedule] (optional)`, a list of operational schedules for the space

#### Behaviours (Methods)
* `add_zone`: adds a zone to the space
* `remove_zone`: removes a zone from the space
* `add_schedule`: adds an operational schedule to the space
* `remove_schedule`: removes an operational schedule from the space

### [AbstractFloorSpace](https://github.com/peteryefi/metamenth/blob/main/structure/interfaces/abstract_floor_space.py)
This class defines common properties (attributes) and behaviours that are common to spaces on a building floor.
It inherits all the attributes and behaviours of `AbstractSpace`. 

### Relationships
* All `AbstractFloorSpace` have **_one-to-many_** relationships with `AbstractFloorSpace` (a space on a floor can have another space as an adjacent space) and `AbstractTransducer`.

#### Attributes
* `area`: `AbstractMeasure`, representing the area of the floor space with a value of measurement unit
* `name`: `string`, the name of the floor space
* `location`: `string (optional)`, the location of the floor space
* `adjacent_spaces`: `List[AbstractFloorSpace] (optional)`, a list of adjacent floor spaces
* `transducers`: `List[AbstractTransducer] (optional)`, a list of transducers associated with the floor space
* `meter`: `Meter (optional)`, the meter in this space

#### Behaviours (Methods)
* `add_adjacent_space`: adds an adjacent floor space
* `remove_adjacent_space`: removes an adjacent floor space
* `add_transducer`: adds a transducer to the floor space
* `remove_transducer`: removes a transducer from the floor space
* `__eq__`: checks if two floor spaces are equal based on their names

### [Floor](https://github.com/peteryefi/metamenth/blob/main/structure/floor.py)
This class defines a building's floor. The `Floor` class inherits all the properties and behaviours from `AbstractSpace`. 

### Relationships
* `Floor` has a **_one-to-many_** relationship with `Room` and a **_one-to-many_** relationship with `OpenSpace`.

#### Attributes
* `description`: `string`, a description of the floor
* `number`: `integer`, the floor number
* `floor_type`: `FloorType`, the type of floor
* `open_spaces`: `List[OpenSpace]`, a list of open spaces on the floor
* `rooms`: `List[Room]`, a list of rooms on the floor

_NB: A `Floor must have at least one `Room` or `OpenSpace.`_

#### Behaviours (Methods)
* `add_open_spaces`: Adds one or multiple OpenSpaces to the floor
* `add_rooms`: Adds one or multiple rooms to the floor
* `remove_open_space`: Removes an open space from the floor
* `remove_room`: Removes a room from the floor
* `get_open_space_by_uid`: Retrieves an open space given the UID
* `get_room_by_uid`: Retrieves a room given the UID
* `get_open_space_by_name`: Retrieves an open space given the name
* `get_room_by_name`: Retrieves a room given the name
* `get_rooms`: Retrieves rooms based on attribute values
* `get_open_spaces`: Retrieves open spaces based on attribute values

### [Room](https://github.com/peteryefi/metamenth/blob/main/structure/room.py)
`Room` defines a room on the `Floor` of a `Building`. `Room` inherits all the properties and behaviours of `AbstractFloorSpace`. 
 
#### Attributes
* `name`: `string`, the name of the room
* `room_type`: `RoomType`, the type of the room

#### Behaviours (Methods)
* `__str__`: Returns a string representation of the room

### [OpenSpace](https://github.com/peteryefi/metamenth/blob/main/structure/open_space.py)
`OpenSpace` defines open spaces e.g., corridor, on the `Floor` of a `Building`. `OpenSpace` inherits all the properties and behaviours of `AbstractFloorSpace`.

#### Attributes
* `space_type`: `OpenSpaceType`, the type of open space

#### Behaviours (Methods)
* `__str__()`: Returns a string representation of the open space




