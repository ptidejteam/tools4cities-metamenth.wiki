MetamEnTh EnergySystem models energy systems within buildings. It has classes to model renewable and non-renewable energy sources and energy storage systems.

<img src="https://github.com/user-attachments/assets/42df5ca8-a48c-4713-ae08-5a2873bd31d6" alt="MetamEnTh EnergySystem"/>

Figure 1.0: MetamEnTh EnergySystem, showing the various classes and their relationships

<img src="https://github.com/user-attachments/assets/5098afb7-7779-42e1-8050-542f81ffafd8" alt="MetamEnTh EnergySystem Behaviours" />

Figure 2.0: MetamEnTh EnergySystem, showing classes and the methods they possess

## Classes and Their Relationships
All classes (entities) have auto-generated IDs (UID) to uniquely identify objects created from them.

### [AbstractCommonEnergySystem](https://github.com/peteryefi/metamenth/blob/main/energy_system/interfaces/abstract_common_energy_system.py)
This class serves as the parent class for most `EnergySystem` classes. All energy systems inherit the attributes of this class. 
 
#### Parent Class
[AbstractDynamicEntity](https://github.com/peteryefi/metamenth/blob/main/datatypes/interfaces/abstract_dynamic_entity.py)

#### Relationships
* `AbstractCommonEnergySystem` has a **_one-to-one_** relationship with `SchedulableEntity`

#### Attributes
* `name`: `string`, the name of the energy system
* `model`: `string (Optional)`, the model of the energy system
* `manufacturer`: `string (Optional)`, the manufacturer of the energy system
* `meter`: `AbstractReader (Optional)`, a meter that may be installed on the energy system

#### Behaviours (Methods)
None

### [AbstractEnergySystem](https://github.com/peteryefi/metamenth/blob/main/energy_system/interfaces/abstract_energy_system.py)
This class serves as the parent class for renewable and non-renewable energy systems.
 
#### Parent Class
[AbstractCommonEnergySystem](https://github.com/peteryefi/metamenth/blob/main/energy_system/interfaces/abstract_common_energy_system.py)

#### Relationships
None

#### Attributes
* `inverter`: `bool`, indicates whether an energy system has inverter or not
* `unit`: `MeasurementUnit`, the measurement unit for whatever phenomenon measured from the energy system
* `manufacturing_year`: `int (Optional)`, the manufacturing year of the energy system
* `capacity`: `AbstractMeasure (Optional)`, the capacity of the energy system for the measured phenomenon

#### Behaviours (Methods)
None

### [AbstractElectrical](https://github.com/peteryefi/metamenth/blob/main/energy_system/interfaces/abstract_electrical.py)
This class serves as the parent class for a subset of energy systems categorised as electricals.
 
#### Parent Class
[AbstractCommonEnergySystem](https://github.com/peteryefi/metamenth/blob/main/energy_system/interfaces/abstract_common_energy_system.py)

#### Relationships
None

#### Attributes
* `power_state`: `PowerState`, the power state of the electrical system

#### Behaviours (Methods)
None