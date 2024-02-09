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

### [Envelope](https://github.com/peteryefi/metamenth/blob/main/structure/envelope.py)
This class defines a building's outer (and inner) covering with multiple `Covers`. 
An `Envelope` has a **_one to many_** relationship with `Cover`
#### Attributes
* `covers`: `List[Cover]`, a list of covers (e.g., wall, roof) associated with the building.

#### Behaviours (Methods)
* `add_cover`: adds a cover to the building
* `get_covers_by_uid`: retrieves a cover by its unique identifier
* `get_covers`: retrieves covers based on specified attributes and their values

### [Cover](https://github.com/peteryefi/metamenth/blob/main/structure/cover.py)
This class defines the cover that makes up the envelope of a building.
A `Cover` has a **_one to many_** relationship with `Layer` 

#### Attributes
* `cover_type`: `CoverType`, the type of building cover
* `layers`: `List[Layer]`, a list of layers (e.g., external wall) in the building cover

#### Behaviours (Methods)
* `add_layer`: adds a layer (e.g., external wall) to the building cover
* `get_layer_by_uid`: retrieves a layer by its unique identifier
* `get_layers`: retrieves layers based on specified attributes and their values

### [Layer](https://github.com/peteryefi/metamenth/blob/main/structure/layer.py)
This class defines a layer in the cover of a building.
A `Layer` has a **_one to one_** relationship with `Material`

#### Attributes
* `height`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., cm) for the height of the layer
* `length`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., cm) for the length of the layer
* `thickness`: `AbstractMeasure`, consisting of a value and unit of measurement (e.g., cm) for the thickness of the layer
* `material`: `Material`, the material that makes up the layer
* `has_vapour_barrier`: `bool`, indicates whether the layer has a vapour barrier
* `has_air_barrier`: `bool`, indicates whether the layer has an air barrier

#### Behaviours (Methods)
* No specific methods provided.


### [AbstractSpace](https://github.com/peteryefi/metamenth/blob/main/structure/interfaces/abstract_space.py)
This abstract class defines attributes and methods common to all space entities: floors, rooms and open spaces.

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

### [AbstractFloorSpace](https://github.com/peteryefi/metamenth/blob/main/structure/interfaces/abstract_floor_space.py)
#### Attributes
* `area`: `AbstractMeasure`, representing the area of the floor space with a value of measurement unit.
* `name`: `string`, the name of the floor space.
* `location`: `string (optional)`, the location of the floor space.
* `adjacent_spaces`: `List[AbstractFloorSpace] (optional)`, a list of adjacent floor spaces.
* `transducers`: `List[AbstractTransducer] (optional)`, a list of transducers associated with the floor space.

#### Behaviours (Methods)
* `add_adjacent_space`: adds an adjacent floor space.
* `remove_adjacent_space`: removes an adjacent floor space.
* `add_transducer`: adds a transducer to the floor space.
* `remove_transducer`: removes a transducer from the floor space.
* `__eq__`: checks if two floor spaces are equal based on their names.
