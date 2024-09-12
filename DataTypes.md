The `DataTypes` package has classes that model custom data objects used by various `MetamEnTh` classes. 

## Classes and Their Relationships

### [AbstractDynamicEntity](https://github.com/peteryefi/metamenth/blob/main/datatypes/interfaces/abstract_dynamic_entity.py)
This is a generic parent class for all MetamEnTh classes that have transducers, e.g., sensors

#### Parent Class
None

#### Relationships
* `AbstractDynamicEntity` has a **_one-to-many_** relationship with `AbstractTransducer`. 

#### Attributes
* `transducers`: `List[AbstractTransducer]`, transducers (sensors and actuators) that classes that inherit from `AbstractDynamicEntity` possess

#### Behaviours (Methods)
* `add_transducer(new_transducer: AbstractTransducer)`: adds a transducer to children classes of `AbstractDynamicEntity`
* `remove_transducer(new_transducer: AbstractTransducer)`: removes a transducer from children classes of `AbstractDynamicEntity`
* `get_transducer_by_name(name) -> AbstractTransducer`: searches for a transducer by name
* `get_transducer_by_uid(name) -> AbstractTransducer`: searches for a transducer by its unique identifier
* `get_transducers(search_terms: Dict) -> ['AbstractTransducer']`: searches for transducers based on attributes and their values