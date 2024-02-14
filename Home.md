MetamEnTh (Metamodel for Energy Things) is an object-oriented metamodel that aims to model buildings and their mechanical, electrical and plumbing (MEP) works to provide a vendor-agnostic representation of buildings and their systems. Buildings have various systems that work together to ensure optimal indoor condition and efficient energy consumption. MetamEnTh's goal is to model the energy entities and their relationships, and the data they generate to facility energy efficiency research work in buildings.  

MetamEnTh has six packages as shown in Figure 1.0 below

<img src="https://github.com/peteryefi/metamenth/assets/8558517/e4055f74-a3e5-4980-bd23-eeac9a6cd526" alt="metamenth-v2" width="900" height="600">

Figure 1.0: High-level overview of MetamEnTh


# MetamEnTh Packages

- **Structure:** This package consists of spatial entities in a building, like rooms, floors, and open spaces and their relationships. 
- **MeasureInstrument:** This package represents a building's weather station and the meters that measure different weather phenomena. We also model the data tables to hold the data that meters and sensors will measure in this package. 
- **Subsystem:** MetamEnTh Subsystem package has two main parts which mainly consist of *energy-consuming* entities within buildings: **BuildingControlSystem** and **Appliance**, dedicated to modelling control systems and appliances, respectively.
  - **BuildingControlSystem:** This currently has a single **ControlSystem**, the HVAC system, its entities, and their relationships, and associations with other entities such as **Transducer**.
  - **Appliance:** This class models all appliances and smart devices and their relationships with other entities like **Transducer** and spatial elements.
- **Transducer:** The transducer package models **Sensor** and **Actuator**, and their relationships with other entities.
- **EnergySystem:** This models the energy systems within buildings. It has three main subclasses that focus on renewable and non-renewable energy sources and energy storage systems.
  - **RenewableEnergySystem:** This class of MetamEnTh models renewable energy sources. It includes two main subclasses, which are **SolarPV** and **Wind**.
  - **NonRenewableEnergySystem:** This represents the non-renewable energy sources and currently has a single subclass, **Engine**.
  - **Storage:** This models energy storage systems (which may also produce energy after storage) and has three main subclasses: **Battery**, **ElectricVehicle**, and **SuperCapacitor**.
- **Virtual:** The virtual package of MetamEnTh models the logical divisions within a built environment, mainly consisting of **Thermal** and **Lighting** zones. 

