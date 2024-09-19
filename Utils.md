The `Utils` package in MetamEnTh serves as a collection of utility classes and methods designed to support various operations and functionalities required by other entities within the system. These utility methods encapsulate common, reusable logic, promoting code reusability, maintainability, and modularity throughout MetamEnTh. 


### [EntityInsert](https://github.com/peteryefi/metamenth/blob/main/utils/entity_insert.py)
This class provides utility methods for adding entities to other entities that have a _one-to-many_ relationship with the entity being added
 
#### Parent Class
None

#### Relationships
None

#### Attributes
None

#### Behaviours (Methods)
* `insert_zone(entity, zone: Zone, building: Building)`: this utility method adds a zone to entities that possess the `zones` attribute, e.g., room
* `insert_building_entity(entity_list, entity, entity_type, entity_object)`: this utility method adds an entity to another entity, e.g., adding a room to a floor, adding a sensor to a room, etc.
* `_insert_unique(name: str)`: this method is used by `insert_building_entity` when the entity to be added to another entity has to be unique