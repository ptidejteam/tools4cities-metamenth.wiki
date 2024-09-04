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
This serves as the parent class for all subsystems. All subsystems inherit the attributes of this class. 
 
#### Parent Class
None.

#### Relationships
None. 

#### Attributes
* `name`: `string`, the name of the subsystem, e.g., HVAC system

#### Behaviours (Methods)
None.


### [BuildingControlSystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/building_control_system.py)
This class models various control systems in a building. 
#### Parent Class
[AbstractSubsystem](https://github.com/peteryefi/metamenth/blob/main/subsystem/interfaces/abstract_subsystem.py)

#### Relationships
* `BuildingControlSystme` has a **_one-to-one_** relationship with `HVACSystem`. 

#### Attributes
* `hvac_system`: `HVACSystem`, the HVAC control system

#### Behaviours (Methods)
None.

