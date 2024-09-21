MetamEnTh has various visitors that traverse objects and gather data based on various criteria. All visitors inherit from the `AbstractSpaceVisitor`

## `AbstractSpaceVisitor`

`AbstractSpaceVisitor` is an abstract base class designed to define an interface for visiting different spaces in buildings. It allows for customized visits to buildings, floors, rooms, and open spaces based on specified criteria.

### Initialization

#### `__init__(self, floor_criteria: Dict, room_criteria: Dict, open_space_criteria: Dict)`

Initializes an `AbstractSpaceVisitor` instance with criteria for filtering down sensor searches within various building spaces.

**Parameters:**

- `floor_criteria`: `Dict` - Criteria to filter the sensor search to specific floors.
- `room_criteria`: `Dict` - Criteria to filter the sensor search to specific rooms.
- `open_space_criteria`: `Dict` - Criteria to filter the sensor search to specific open spaces.

**Attributes:**

- `self._floor_criteria`: Holds the filtering criteria for floors.
- `self._room_criteria`: Holds the filtering criteria for rooms.
- `self._open_space_criteria`: Holds the filtering criteria for open spaces.
- `self.found_entities`: A list to store found entities that match the given criteria.

### Abstract Methods

The following methods must be implemented by any subclass that inherits from `AbstractSpaceVisitor`.

#### `visit_building(self, building)`

Defines the operation for visiting a building. The method iterates over all floors in the building and calls the `accept` method on each floor to invoke the visitor.

**Parameters:**

- `building`: `Building` - The building object to be visited. Should have an `address` attribute and a method `get_floors()` to retrieve its floors.

**Output:**

Prints a message indicating the building being visited and iterates over its floors.

#### `visit_floor(self, floor)`

Defines the operation for visiting a floor. It filters the visit based on the given criteria for floors, and if matched, it further visits rooms and open spaces within the floor.

**Parameters:**

- `floor`: `Floor` - The floor object to be visited. Should have a `number` attribute and methods `get_rooms()` and `get_open_spaces()` to retrieve rooms and open spaces.

**Output:**

Prints a message indicating the floor being visited and iterates over its rooms and open spaces.

#### `visit_room(self, room)`

Defines the operation for visiting a room. This method is abstract and must be implemented by subclasses.

**Parameters:**

- `room`: `Room` - The room object to be visited.

**Output:**

Must be defined by the subclass.

#### `visit_open_space(self, open_space)`

Defines the operation for visiting an open space. This method is abstract and must be implemented by subclasses.

**Parameters:**

- `open_space`: `OpenSpace` - The open space object to be visited.

**Output:**

Must be defined by the subclass.

### Utility Methods

#### `_match_criteria(self, entity, criteria)`

Compares a given entity against the specified criteria to check if it meets the search conditions.

**Parameters:**

- `entity`: `Entity` - The entity being compared to the search criteria. The entity must have a `get()` method to access its attributes.
- `criteria`: `Dict` - The filter criteria. Keys represent attribute names and values represent the expected values to match.

**Returns:**

- `bool`: `True` if the entity matches the criteria, `False` otherwise.

**Behaviour:**

- If no criteria are provided, the method returns `True` by default.
- It supports both single-value and list-based matching.
- For entities with attributes of type `AbstractEnum`, it matches against the `value` attribute of the enum.
- The method safely handles entities that may not have all attributes present, catching `AttributeError` exceptions.
