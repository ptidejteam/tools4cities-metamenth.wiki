MetamEnTh Subsystem has two main classes: *BuildingControlSystem* and *Appliance*, with *BuildingControlSystem* having one control system class, *HVACSystem*, in a composition (a whole-part relationship where *BuildingControlSystem* is the whole and *HVACSystem*, the part relationship. This design allows the extension and inclusion of other control systems in MetamEnTh in the future.

<img src="https://github.com/user-attachments/assets/73b5814a-53e8-4785-b918-41695285082d" alt="MetamEnTh Subsystem"/>

Figure 1.0: MetamEnTh Subsystem, showing the various classes and their relationships, including the HVAC building control system


<img src="https://github.com/user-attachments/assets/976f1584-dcf7-4c38-a2f0-e4afa416f83b" alt="MetamEnTh Subsystem Behaviours" />

Figure 2.0: MetamEnTh Subsystem, showing classes and the methods they possess


<img src="https://github.com/user-attachments/assets/3d614330-b9d2-4cda-b21a-c07b3b4b34bb" alt="MetamEnTh Appliance Subsystem" />

Figure 3.0: MetamEnTh Appliance Subsystem class and its relationship with other classes


## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [AbstractSubsystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_subsystem.py)
This class serves as the parent class for all subsystems. All subsystems inherit the attributes of this class. 
 
#### Parent Class
None

#### Relationships
None 

#### Attributes
* `name`: `string`, the name of the subsystem, e.g., HVAC system

#### Behaviours (Methods)
None


### [BuildingControlSystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/building_control_system.py)
This class models various control systems in a building. 
#### Parent Class
[AbstractSubsystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_subsystem.py)

#### Relationships
* `BuildingControlSystem` has a **_one-to-one_** relationship with `HVACSystem`. 

#### Attributes
* `hvac_system`: `HVACSystem`, the HVAC control system

#### Behaviours (Methods)
None

### [Appliance](https://github.com/peteryefi/metamenth/blob/main/subsystem/appliance.py)
The `Appliance` class of subsystem models appliances in a building. 

#### Parent Classes
[AbstractSubsystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_subsystem.py)
[AbstractDynamicEntity](https://github.com/peteryefi/metamenth/blob/main/datatypes/interfaces/abstract_dynamic_entity.py)

#### Relationships
* `AbstractFloorSpace` has a **_one-to-many_** relationship with `Appliance`, e.g., a room can have multiple appliances
* `Appliance` has one **_one-to-many_** relationship with `Transducer`, e.g., an appliance can have multiple sensors

#### Attributes
* `hvac_system`: `HVACSystem`, the HVAC control system
* `appliance_category`: `ApplianceCategory`, the appliance category, e.g., home appliance.
* `appliance_type` : `List[ApplianceType]`, the appliance type, e.g., photocopier
* `manufacturer`: `string`, the manufacturer of the appliance
* `consumption_capacity`: `AbstractMeasure`, the power consumption capacity of the appliance
* `rated_device_measure`: `RatedDeviceMeasure`, the rated device measure of the appliance
* `operating_conditions`: `List[ContinuousMeasure]`, the operating conditions of the appliance

#### Behaviours (Methods)
Inherits methods from parent classes.

### [AbstractVentilationComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_ventilation_component.py)
This class serves as the parent class for all ventilation-related entities. 

#### Parent Classes
[AbstractDynamicEntity](https://github.com/peteryefi/metamenth/blob/main/datatypes/interfaces/abstract_dynamic_entity.py)

#### Relationships
None

#### Attributes
* `name`: `string`, the name of the ventilation component
* `operating_conditions`: `List[ContinuousMeasure]`, the operating conditions of the appliance

#### Behaviours (Methods)
None

### [BaseboardHeater](https://github.com/peteryefi/metamenth/blob/main/subsystem/baseboard_heater.py)
This class models baseboard heaters in buildings. 

#### Parent Classes
[AbstractVentilationComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_ventilation_component.py)

#### Relationships
Inherits relationships from parent classes, e.g., `AbstractFloorSpace` (e.g., room) has **_one-to-many_** relationship with `AbstractVentilationComponent` (e.g., baseboard heater)

#### Attributes
* `heating_type`: `HeatingType`, the heating type of the baseboard heater, e.g., HYDRONIC
* `power_state`: `PowerState`, the power state of the baseboard heater, e.g., ON

#### Behaviours (Methods)
None

### [HVACSystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/hvac_system.py)
This models Heating, Ventilation, and Air-Conditioning (HVAC) systems in buildings. 

#### Parent Classes
None

#### Relationships
* `HVACSystem` has **_one-to-many_** relationship with `VentilationSystem`
* `BuildingControlSystem` has **_one-to-one_** relationship with `HVACSystem`

#### Attributes
* `ventilation_systems`: `List[VentilationSystem]`, the ventilation systems of an HVAC system

#### Behaviours (Methods)
None

### [RadiantSlab](https://github.com/peteryefi/metamenth/blob/main/subsystem/radiant_slab.py)
This class models radiant slabs used in some buildings to provide additional heating. 

#### Parent Classes
[AbstractVentilationComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_ventilation_component.py)

#### Relationships
* Inherits relationships from parent classes, e.g., `AbstractFloorSpace` (e.g., room) has **_one-to-many_** relationship with `AbstractVentilationComponent` (e.g., radiant slabs)

#### Attributes
* `radiant_slab_type`: `RadiantSlabType`, the type of radiant slab, e.g., ELECTRIC

#### Behaviours (Methods)
None

### [ThermalStorage](https://github.com/peteryefi/metamenth/blob/main/subsystem/thermal_storage.py)
The `ThermalStorage` class models systems to store thermal energy in buildings. 

#### Parent Classes
[AbstractVentilationComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_ventilation_component.py)

#### Relationships
* Inherits relationships from parent classes, e.g., `AbstractFloorSpace` (e.g., room) has **_one-to-many_** relationship with `AbstractVentilationComponent` (e.g., thermal storage)

#### Attributes
* Inherit attributes from parent classes 

#### Behaviours (Methods)
None

### [VentilationSystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/ventilation_system.py)
The `VentilationSystem` class models ventilation systems with air handling units (AHU). 

#### Parent Classes
None

#### Relationships
* `VentilationSystem` has **_one-to-one_** relationship with `Duct`
* `VentilationSystem` has **_one-to-many_** relationship with `AbstractVentilationComponent`
* `VentilationSystem` has **_one-to-many_** relationship with `Engine`

#### Attributes
* `ventilation_type`: `VentilationType`, the type of ventilation system, e.g., AHU 
* `principal_duct`: `Duct`, the principal air duct of the ventilation system
* `components`: `List[Union[AbstractVentilationComponent, Engine]]`, a list of entities, e.g., baseboard heaters, possessed by the ventilation system

#### Behaviours (Methods)
* `get_components(search_terms: Dict) -> [Union[AbstractVentilationComponent, Engine]]`: searches for ventilation components in a ventilation system
* `add_component(component: Union[AbstractVentilationComponent, Engine])`: adds a ventilation component to a ventilation system
* `remove_component(component: Union[AbstractVentilationComponent, Engine])`: removes a ventilation component from a ventilation system

### [AbstractDuctConnectedComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/hvac_components/interfaces/abstract_duct_connected_component.py)
The `AbstractDuctConnectedComponent` is the parent class for all entities connected to a ventilation duct.  

#### Parent Classes
[AbstractHVACComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/hvac_components/interfaces/abstract_hvac_component.py)

#### Relationships
Inherits relationships from the parent class

#### Attributes
* `ducts`: `List[Duct]`, ventilation ducts that are connected to ventilation components
* `vfd`: `VariableFrequencyDrive`, variable frequency drives that are installed on ventilation components

#### Behaviours (Methods)
* `add_duct(duct: Dict)`: adds ventilation duct to a ventilation component. This captures all the ventilation ducts a ventilation component is connected to

### [AbstractHVACComponent](https://github.com/peteryefi/metamenth/blob/main/subsystem/hvac_components/interfaces/abstract_hvac_component.py)
The `AbstractHVACComponent` is the parent class for all HVAC-related entities.  

#### Parent Classes
[AbstractDynamicEntity](https://github.com/peteryefi/metamenth/blob/main/datatypes/interfaces/abstract_dynamic_entity.py)

#### Relationships
* `AbstractHVACComponent` has **_one-to-one_** relationship with `SchedulableEntity`

#### Attributes
* `name`: `string`, the name of the HVAC component
* `meter`: `AbstractReader (optional)`, a meter that may be installed on the HVAC component
* `rated_device_meassure`: `RatedDeviceMeasure (optional)`, the rated device measure of the HVAC component
* `schedulable_entity`: `SchedulableEntity`, models the various operational schedules of the HVAC component
* `operating_conditions`: `List[ContinuousMeasure]`, the operating conditions of the HVAC component
* `spaces`: `List[AbstractFloorSpace]`, the spaces, e.g., room, that contain or are serviced by the HVAC component
* `status_measure`: `List[StatusMeasure]`, the power status of the HVAC component recorded over time

#### Behaviours (Methods)
* `add_spaces(space: [AbstractFloorSpace])`: adds spaces serviced by an HVAC component or the space that contains the HVAC component
* `remove_spaces(space: AbstractFloorSpace)`: remove spaces from an HVAC component
* `get_spaces(search_terms: Dict) -> [AbstractFloorSpace]`: searches for various spaces serviced by (or that contain) an HVAC component
* `add_status_measure(status: StatusMeasure)`: records the power status of an HVAC component at a particular time
* `remove_status_measure(status: StatusMeasure)`: removes the power status at a particular time from an HVAC component 
* `get_status_measure(search_terms: Dict) -> [StatusMeasure]`: searches for power status data of an HVAC component based on attributes and their values
* `get_status_measure_by_date(from: str, to: str) -> [StatusMeasure]`: searches for power status data of an HVAC component with date and time
