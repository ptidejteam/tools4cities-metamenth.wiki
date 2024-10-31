MetamEnTh EnergySystem models energy systems within buildings. It has classes to model renewable and non-renewable energy sources and energy storage systems.

<img src="https://github.com/user-attachments/assets/42df5ca8-a48c-4713-ae08-5a2873bd31d6" alt="MetamEnTh EnergySystem"/>

Figure 1.0: MetamEnTh EnergySystem, showing the various classes and their relationships

<img src="https://github.com/user-attachments/assets/5098afb7-7779-42e1-8050-542f81ffafd8" alt="MetamEnTh EnergySystem Behaviours" />

Figure 2.0: MetamEnTh EnergySystem, showing classes and the methods they possess

## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [AbstractCommonEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_common_energy_system.py)
This class serves as the parent class for most `EnergySystem` classes. All energy systems inherit the attributes of this class. 
 
#### Parent Class
[AbstractDynamicEntity](https://github.com/ptidejteam/metamenth/tree/main/metamenth/datatypes/interfaces/abstract_dynamic_entity.py)

#### Relationships
* `AbstractCommonEnergySystem` has a **_one-to-one_** relationship with `SchedulableEntity`

#### Attributes
* `name`: `string`, the name of the energy system
* `model`: `string (Optional)`, the model of the energy system
* `manufacturer`: `string (Optional)`, the manufacturer of the energy system
* `meter`: `AbstractReader (Optional)`, a meter that may be installed on the energy system

#### Behaviours (Methods)
None

### [AbstractEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_energy_system.py)
This class serves as the parent class for renewable and non-renewable energy systems.
 
#### Parent Class
[AbstractCommonEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/nergysystem/interfaces/abstract_common_energy_system.py)

#### Relationships
None

#### Attributes
* `inverter`: `bool`, indicates whether an energy system has inverter or not
* `unit`: `MeasurementUnit`, the measurement unit for whatever phenomenon measured from the energy system
* `manufacturing_year`: `int (Optional)`, the manufacturing year of the energy system
* `capacity`: `AbstractMeasure (Optional)`, the capacity of the energy system for the measured phenomenon

#### Behaviours (Methods)
None

### [AbstractElectrical](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_electrical.py)
This class serves as the parent class for a subset of energy systems categorised as electricals.
 
#### Parent Class
[AbstractCommonEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_common_energy_system.py)

#### Relationships
None

#### Attributes
* `power_state`: `PowerState`, the power state of the electrical system

#### Behaviours (Methods)
None

### [ImmobileStorageEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/immobile_storage_energy_system.py)
This class serves as the parent class for immobile storage systems.
 
#### Parent Class
[AbstractEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_energy_system.py)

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

### [MobileStorageEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/mobile_storage_energy_system.py)
This class serves as the parent class for mobile storage systems.
 
#### Parent Class
[AbstractEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_energy_system.py)

#### Relationships
None

#### Attributes
None

#### Behaviours (Methods)
None

### [Battery](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/battery.py)
This class models battery energy storage systems.
 
#### Parent Class
[ImmobileStorageEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/immobile_storage_energy_system.py)

#### Relationships
None

#### Attributes
None

#### Behaviours (Methods)
None

### [ElectricVehicle](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/electric_vehicle.py)
`ElectricVehicle` class models electric vehicles as storage energy systems (e.g., for charging and/or discharging their energy).
 
#### Parent Class
[MobileStorageEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/mobile_storage_energy_system.py)

#### Relationships
None

#### Attributes
* `v2g_capability`: `bool (default is False)`, indicates whether the electric vehicle can return electricity to the grid
* `v2g_power_limit`: `BinaryMeasure (optional)`, the maximum amount of power that the electric vehicle to draw from or give to the grid
* `v2g_mode`: `V2GMode (optional)`, the operational mode of the electrical vehicle, e.g., FREQUENCY_REGULATION

#### Behaviours (Methods)
None

### [SuperCapacitor](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/super_capacitor.py)
The `SuperCapacitor` class models supercapacitors in built environments.
 
#### Parent Class
[ImmobileStorageEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/storage_system/immobile_storage_energy_system.py)

#### Relationships
None

#### Attributes
None

#### Behaviours (Methods)
None

### [Alternator](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/electricals/alternator.py)
The `Alternator` class models electrical alternators in built environments.
 
#### Parent Class
[AbstractElectrical](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_electrical.py)

#### Relationships
None

#### Attributes
* `power_rating`: `BinaryMeasure (optional)`, the power rating of the alternator

#### Behaviours (Methods)
None

### [AutomaticTransferSwitch](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/electricals/automatic_transfer_switch.py)
The `AutomaticTransferSwitch` class models automatic transfer switches (ATS) in built environments.
 
#### Parent Class
[AbstractElectrical](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_electrical.py)

#### Relationships
None

#### Attributes
* `power_source_type`: `ATSPowerSourceType (optional)`, the power source type of the ATS, e.g., UTILITY_GENERATOR
* `transition_type`: `ATSTransitionType (optional)`, the transition type of the ATS, e.g., OPEN
* `operation_mode`: `ATSOperationMode (optional)`, the operation mode of the ATS, e.g., MANUAL
* `switching_mechanism`: `ATSSwitchingMechanism (optional)`, the switching mechanism of the ATS, e.g., CONTRACTOR

#### Behaviours (Methods)
None

### [UninterruptiblePowerSupply](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/electricals/uninterruptible_power_supply.py)
The `UninterruptiblePowerSupply` class models uninterruptible power supplies (UPS) in built environments.
 
#### Parent Class
[AbstractElectrical](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_electrical.py)

#### Relationships
* `UninterruptiblePowerSupply` has a **_one-to-many_** relationship with `ImmobileStorageEnergySystem`

#### Attributes
* `phase`: `UPSPhase`, the phase used by the UPS, e.g., SPLIT
* `noise_filtering`: `bool (default is False)`, indicates whether the UPS has noise filtering capabilities
* `surge_suppression`: `bool (default is False)`, indicates whether the UPS has surge suppression capabilities
* `power_rating`: `BinaryMeasure (optional)`, the power rating of the UPS
* `storage_systems`: `List[ImmobileStorageEnergySystem]`, the storage systems associated with the UPS

#### Behaviours (Methods)
* `add_storage_system(storage_system: ImmobileStorageEnergySystem)`: adds a storage system to a UPS
* `remove_storage_system(storage_system: ImmobileStorageEnergySystem)`: removes a storage system from a UPS
* `get_storage_system_by_name(name) -> ImmobileStorageEnergySystem`: searches for an immobile storage system given its name

### [Engine](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/engine.py)
The `Engine` class models engines that are part of HVAC and energy systems in built environments.
 
#### Parent Class
[NonRenewableEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/non_renewable_energy_system.py)

#### Relationships
None

#### Attributes
* `engine_type`: `EngineType`, the type of engine, e.g., FUEL_CELL
* `engine_mode`: `EngineMode`, the engine mode of operation, e.g., CO_GENERATION
* `engine_sub_type`: `EngineSubType`, the type of engine indicated by the fuel used, e.g., PROPANE

#### Behaviours (Methods)
None

### [SolarPV](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/solar_pv.py)
The `SolarPV` class models solar panels that may be installed on some buildings.
 
#### Parent Class
[RenewableEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/renewable_energy_system.py)

#### Relationships
None

#### Attributes
* `solar_pv_type`: `SolarPVType`, the type of solar panel, e.g., BUILDING_INTEGRATED_PHOTOVOLTAIC
* `cell_type`: `CellType`, the cell type used by the solar panels, e.g., POLYCRYSTALLINE
* `thermal_capacity`: `BinaryMeasure (optional)`, the thermal capacity of the solar panels
* `module_area`: `BinaryMeasure (optional)`, the module area of the solar panel

#### Behaviours (Methods)
None

### [WindMill](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/wind_mill.py)
The `WindMill` class models windmills that may serve as renewable energy sources for buildings.
 
#### Parent Class
[RenewableEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/renewable_energy_system.py)

#### Relationships
None

#### Attributes
* `number_of_turbines`: `int`, the number of turbines for the windmill
* `turbine_type`: `WindTurbineType`, the turbine type of the windmill, e.g., VERTICAL_AXIS_WIND_TURBINE_ON_SHORE

#### Behaviours (Methods)
None

### [NonRenewableEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/non_renewable_energy_system.py)
The `NonRenewableEnergySystem` serves as the parent class for all non-renewable energy system classes in MetamEnTh.
 
#### Parent Class
[AbstractEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_energy_system.py)

#### Relationships
None

#### Attributes
None

#### Behaviours (Methods)
None

### [RenewableEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/renewable_energy_system.py)
The `RenewableEnergySystem` serves as the parent class for all renewable energy system classes in MetamEnTh.
 
#### Parent Class
[AbstractEnergySystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/energysystem/interfaces/abstract_energy_system.py)

#### Relationships
None

#### Attributes
None

#### Behaviours (Methods)
None