The `Utils` package in MetamEnTh serves as a collection of utility classes and methods designed to support various operations and functionalities required by other entities within the system. These utility methods encapsulate common, reusable logic, promoting code reusability, maintainability, and modularity throughout MetamEnTh. 

## Classes

### [ImmobileStorageEnergySystem](https://github.com/peteryefi/metamenth/blob/main/energysystem/storage_system/immobile_storage_energy_system.py)
This class serves as the parent class for immobile storage systems.
 
#### Parent Class
[AbstractEnergySystem](https://github.com/peteryefi/metamenth/blob/main/energysystem/interfaces/abstract_energy_system.py)

#### Relationships
* `ImmobileStorageEnergySystem` has a **_one-to-many_** relationship with `RenewableEnergySystem`

#### Attributes
* `energy_source`: `EnergySource`, the source of energy for the storage system
* `technology`: `Union[BatteryTech, CapacitorTech]`, the energy storage technology
* `renewable_sources`: `List[RenewableEnergySystem]`, the renewable energy sources for the storage system

#### Behaviours (Methods)
* `add_renewable_energy_source(renewable_energy_source: RenewableEnergySystem)`: adds a renewable energy source to a mobile storage system
* `remove_renewable_energy_source(renewable_energy_source: RenewableEnergySystem)`: removes a renewable energy source from a mobile storage system
* `get_renewable_energy_source(name: str)`: searches for an immobile storage system given its name