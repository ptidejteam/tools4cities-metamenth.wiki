MetamEnTh uses enumerations to define attributes that must be assigned values from a predefined set of string values. These enumerations serve as controlled vocabularies, ensuring that specific attributes are only assigned valid values from this restricted pool. For example, the `PowerState` enumeration provides a predefined set of strings that represent the possible power states for HVAC entities, such as `On`, `Off`, and `Standby`. In cases where none of the predefined values are suitable, users can select the `Other` option. While users cannot directly assign values to the `Other` option, they have the ability to extend the enumeration programmatically by adding new custom values to the list, allowing for greater flexibility and adaptability in modelling diverse scenarios.

All enumerations inherit from the [AbstractEnum](https://github.com/peteryefi/metamenth/blob/main/enumerations/abstract_enum.py) class. `AbstractEnum` has one method `get_enum_type(value: str)` which returns the type of enumeration given the string value of the enumeration. 


### [AirVolumeType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/air_volume_type.py)
* `VARIABLE_AIR_VOLUME` 
* `CONSTANT_AIR_VOLUME`

### [ApplianceCategory](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/appliance_category.py)
* `HOME`
* `OFFICE`
* `SMART`
* `OTHER`
* `NONE`

### [ApplianceType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/appliance_type.py)
* `LIGHT_BULB`
* `KETTLE`
* `MICROWAVE`
* `REFRIGERATOR`
* `FREEZER`
* `THERMOSTAT`
* `COFFEE_MAKER`
* `DOOR_BELL`
* `LOCK`
* `OVEN`
* `AIR_CONDITIONER`
* `PLUG`
* `CAMERA`
* `DISHWASHER`
* `TOASTER`
* `RICE_COOKER`
* `WASHING_MACHINE`
* `TELEVISION`
* `DRYER`
* `PRESSING_IRON`
* `ELECTRIC_FAN`
* `STOVE`
* `BLENDER`
* `PRINTER`
* `SCANNER`
* `PAPER_SHREDDER`
* `LAMINATOR`
* `PHOTOCOPIER`
* `SMOKE_DETECTOR`
* `VACUUM_CLEANER`
* `PROJECTOR`
* `INSTANT_POT`
* `LAPTOP`
* `DESKTOP_COMPUTER`
* `SECURITY_CAMERA`
* `POWER_STRIP`
* `SWITCH`
* `WHITEBOARD`
* `NOTEBOOK`
* `AIR_PURIFIER`
* `HUMIDIFIER`
* `DEHUMIDIFIER`
* `SPEAKER`
* `OTHER`

### [ATSOperationMode](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/ats_operation_mode.py)
* `MANUAL`
* `NON_AUTOMATIC`
* `AUTOMATIC`

### [ATSPowerSourceType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/ats_power_source_type.py)
* `UTILITY_GENERATOR`
* `UTILITY_UTILITY`
* `GENERATOR_GENERATOR`
* `UTILITY_UTILITY_GENERATOR`
* `UTILITY_GENERATOR_GENERATOR`
* `OTHER`

### [ATSSwitchingMechanism](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/ats_switching_mechanism.py)
* `CONTRACTOR`
* `MOLDED_CASE`
* `POWER_FRAME`

### [ATSTransitionType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/ats_transition_type.py)
* `OPEN`
* `CLOSE`

### [BatteryTech](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/battery_tech.py)
* `LITHIUM`
* `RUTHENIUM`
* `NICKEL`
* `OTHER`

### [BoilerCategory](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/boiler_category.py)
* `LPG`
* `NATURAL_GAS`
* `OIL_FIRED`
* `BIOMASS`
* `WOOD_CHIPS`
* `ELECTRICAL`
* `OTHER`

### [BuildingEntity](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/building_entity.py)
* `BUILDING`
* `FLOOR`
* `SCHEDULE`
* `METER`
* `WEATHER_STATION`
* `ROOM`
* `OPEN_SPACE`
* `TRANSDUCER`
* `SPACE`
* `ADJACENT_ZONE`
* `OVERLAPPING_ZONE`
* `ZONE`
* `ADJACENT_SPACE`
* `SUBSYSTEM`
* `APPLIANCE`
* `HVAC_COMPONENT`
* `FLOOR_SPACE`
* `ENERGY_SYSTEM`

### [BuildingOrientation](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/building_orientation.py)
* `NORTH`
* `SOUTH`
* `WEST`
* `EAST`

### [BuildingType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/building_type.py)
* `COMMERCIAL`
* `NON_COMMERCIAL`
* `RESIDENTIAL`

### [CapacitorTech](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/capacitor_tech.py)
* `LEAD_BATTERY`
* `LITHIUM_IRON`
* `NICKEL`

### [CellType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/cell_type.py)
* `MONOCRYSTALLINE`
* `POLYCRYSTALLINE`
* `AMORPHOUS`
* `OTHER`

### [ChillerType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/chiller_type.py)
* `WATER_COOLED`
* `AIR_COOLED`
* `OTHER`

### [CirculationPumpType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/circulation_pump_type.py)
* `CENTRIFUGAL`
* `CONSTANT_PRESSURE`
* `OTHER`

### [CoilMaterial](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/coil_material.py)
* `ALUMINUM`
* `COPPER`
* `STEEL`
* `OTHER`

### [CompressorType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/compressor_type.py)
* `RECIPROCATING_HERMETIC`
* `RECIPROCATING_SEMI_HERMETIC`
* `RECIPROCATING_OPEN`
* `ROTARY_VANE`
* `SCROLL`
* `SCREW`
* `CENTRIFUGAL`
* `OTHER`

### [CoverType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/cover_type.py)
* `ROOF`
* `WALL`
* `FLOOR`
* `WINDOW`
* `DOOR`

### [DamperType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/damper_type.py)
* `BASIC_MANUAL_VOLUME`
* `MANUAL_VOLUME`
* `BACK_DRAFT`
* `BIOMETRIC_BYPASS`
* `OTHER`

### [DataMeasurementType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/data_measurement_type.py)
* `OUTSIDE_TEMPERATURE`
* `HUMIDITY`
* `RELATIVE_HUMIDITY`
* `PRESSURE`
* `PRECIPITATION`
* `WIND_SPEED`
* `WIND_DIRECTION`
* `MOISTURE_CONTENT`
* `SOLAR_RADIATION`
* `GLOBAL_NOMINAL_IRRADIANCE`
* `DIFFUSE_HORIZONTAL_IRRADIANCE`
* `DIRECT_NOMINAL_IRRADIANCE`
* `GLOBAL_HORIZONTAL_IRRADIANCE`
* `EXPORTED_ELECTRICITY`
* `IMPORTED_ELECTRICITY`
* `CONSUMED_ELECTRICITY`

### [DuctConnectionEntityType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/duct_connection_entity_type.py)
* `SOURCE`
* `DESTINATION`

### [DuctSubType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/duct_sub_type.py)
* `FRESH_AIR`
* `RETURN_AIR`
* `GLYCOL`
* `HOT_WATER`
* `COLD_WATER`
* `HOT_AND_COLD_WATER`
* `OTHER`

### [DuctType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/duct_type.py)
* `AIR`
* `WATER`
* `WATER_WITH_ANTI_FREEZE`
* `DHN`
* `OTHER`

### [EnergySource](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/energy_source.py)
* `GRID`
* `RENEWABLE`

### [EngineMode](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/engine_mode.py)
* `HEATING`
* `ELECTRICITY`
* `CO_GENERATION`
* `FUEL`
* `OTHER`

### [EngineSubType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/engine_sub_type.py)
* `DIESEL`
* `BIO_DIESEL`
* `NATURAL_GAS`
* `HYDROGEN`
* `PETROL`
* `COAL`
* `PROPANE`
* `ETHANOL`
* `GEO_THERMAL`
* `GASOLINE`
* `JETFUEL`
* `WOOD`
* `BIOMASS`
* `CHARCOAL`
* `PEAT`
* `OIL`
* `NONE`
* `OTHER`

### [EngineType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/engine_type.py)
* `FUEL_CELL`
* `STIRLING`
* `INTERNAL_COMBUSTION`
* `MICRO_TURBINE`
* `ELECTROLYSER`
* `STEAM`
* `OTHER`

### [FCUPipeSystem](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/fcu_pipe_system.py)
* `TWO_PIPE`
* `FOUR_PIPE`

### [FCUType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/fcu_type.py)
* `CEILING_MOUNTED`
* `STANDALONE`

### [FilterType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/filter_type.py)
* `FIBREGLASS`
* `PLEATED`
* `HIGH_EFFICIENCY_PARTICULAR_AIR`
* `ELECTROSTATIC`
* `CARBON`
* `ULTRAVIOLET_GERMICIDAL_IRRADIATION`
* `MEDIA`
* `OTHER`

### [FloorType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/floor_type.py)
* `REGULAR`
* `BASEMENT`
* `ROOFTOP`

### [HeatExchangerFlowType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/heat_exchanger_flow_type.py)
* `PARALLEL`
* `COUNTER`
* `OTHER`

### [HeatExchangerType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/heat_exchanger_type.py)
* `PLATE`
* `SHELL_AND_TUBE`
* `FIN_TUBE`
* `PLATED_FIN`
* `OTHER`

### [HeatSource](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/heat_source.py)
* `AMBIENT_AIR`
* `EXHAUST_AIR`
* `HORIZONTAL_GROUND_COLLECTOR`
* `VERTICAL_GROUND_COLLECTOR`
* `WATER_WITH_ANTIFREEZE`
* `AQUIFER`
* `OTHER`

### [HeatingType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/heating_type.py)
* `ELECTRIC`
* `HYDRONIC`
* `DIMPLEX`
* `OTHER`

### [HVACType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/hvac_type.py)
* `PERIMETER`
* `INTERIOR`
* `NONE`

### [LayerRoughness](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/layer_roughness.py)
* `VERY_ROUGH`
* `MEDIUM_ROUGH`
* `ROUGH`
* `SMOOTH`
* `VERY_SMOOTH`

### [MaterialType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/material_type.py)
* `EX_WALL_WOOD`
* `EX_WALL_BRICK`
* `EX_WALL_CONCRETE`
* `EX_WALL_CONCRETE_BLOCK`
* `EX_WALL_VARNISHED_CONCRETE_BLOCK`
* `EX_WALL_STEEL`
* `EX_WALL_ALUMINIUM`
* `EX_WALL_FIBRE_CEMENT`
* `EX_WALL_GYPSUM_BOARD`
* `ROOF_STEEL`
* `ROOF_VEGETATION`
* `ROOF_ALUMINIUM`
* `ROOF_COPPER`
* `ROOF_ZINC`
* `ROOF_TIN`
* `ROOF_STAINLESS_STEEL`
* `ROOF_STONE_COATED_STEEL`
* `ROOF_METAL_SHINGLES`
* `ROOF_CONCRETE_TILE`
* `ROOF_GREEN`
* `ROOF_EPMD`
* `WIN_DOOR_WOOD`
* `WIN_DOOR_VINYL`
* `WIN_DOOR_FIBREGLASS`
* `WIN_DOOR_ALUMINIUM`
* `WIN_DOOR_WINDOW_GAS`
* `WIN_DOOR_GLAZING`
* `IN_WALL_FIBREGLASS`
* `IN_WALL_FIRE_PROOF_GYPSUM_BOARD`
* `IN_WALL_ORDINARY_GYPSUM_BOARD`
* `IN_WALL_AIR_GAP`
* `IN_WALL_CELLULOSE`
* `IN_WALL_SPRAY_FOAM`
* `IN_WALL_MINERAL_WOOL`
* `IN_WALL_SEMI_RIGID_INSULATION`
* `IN_WALL_FIBREGLASS_INSULATION`
* `IN_WALL_INSULATION`
* `IN_WALL_METALLIC_STUD`
* `FLOOR_CONCRETE`
* `FLOOR_WOOD`
* `FLOOR_CERAMIC_TILE`
* `FLOOR_NATURAL_STONE`
* `FLOOR_VINYL`
* `FLOOR_BAMBOO`
* `FLOOR_CORK`
* `FLOOR_RUBBER`
* `FLOOR_LINOLEUM`

### [MeasurementUnit](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/measurement_unit.py)
* `AMPERE`
* `CALORIES_PER_GRAM_PER_DEGREE_CELSIUS`
* `CANDELA_PER_SQUARE_METER`
* `CENTIMETERS`
* `CUBIC_CENTIMETER`
* `CUBIC_FEET`
* `CUBIC_FEET_PER_MINUTE`
* `CUBIC_METER`
* `CUBIC_METER_PER_SECOND`
* `CUBIC_METERS_PER_HOUR`
* `DECIBELS`
* `DEGREE_CELSIUS`
* `DEGREES`
* `FEET_PER_SECOND`
* `GALLONS_PER_SECOND`
* `GRAM_PER_CUBIC_METER`
* `GRAM_PER_KILOGRAM`
* `JOULES_PER_KELVIN`
* `JOULES_PER_KILOGRAM_PER_DEGREE_CELSIUS`
* `KILOGRAMS`
* `KILOGRAM_PER_CUBIC_METER`
* `KILOWATTS`
* `KILOWATTS_PER_HOUR`
* `KILOWATTS_PER_SQUARE_METER`
* `LITER`
* `LITERS_PER_SECOND`
* `LUX`
* `MEGAWATTS`
* `METERS`
* `METERS_PER_SECOND`
* `MILLIMETERS`
* `MILLI_AMPERE`
* `MICRO_AMPERE`
* `MICROGRAM_PER_CUBIC_METER`
* `NITS`
* `PARTS_PER_MILLION`
* `PASCAL`
* `PERCENTAGE`
* `POUNDS_PER_CUBIC_FOOT`
* `PRESENCE`
* `R_VALUE`
* `RELATIVE_HUMIDITY`
* `REVOLUTIONS_PER_MINUTE`
* `SQUARE_FEET`
* `SQUARE_METERS`
* `SQUARE_METERS_KELVIN_PER_WATTS`
* `VOLT`
* `WATTS`
* `WATTS_PER_METER_KELVIN`
* `WATTS_PER_METER_SQUARE`
* `WATTS_PER_SQUARE_METER_KELVIN`
* `WATTS_PER_SQUARE_METER_PER_DEGREE_CELSIUS`


### [MeterAccumulationFrequency](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/meter_accumulation_frequency.py)
* `DAILY`
* `WEEKLY`
* `MONTHLY`
* `QUARTERLY`
* `YEARLY`
* `NONE`

### [MeterMeasureMode](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/meter_measure_mode.py)
* `MANUAL`
* `AUTOMATIC`

### [MeterType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/meter_type.py)
* `ELECTRICITY`
* `POWER`
* `FLOW`
* `HEAT`
* `GAS`

### [OpenSpaceType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/open_space_type.py)
* `PARKING_GARAGE`
* `POOL_AREA`
* `OPEN_OFFICE`
* `HALL`
* `CORRIDOR`
* `STAIR_AREA`
* `DINING_AREA`
* `ESCALATOR_AREA`
* `RECEPTION_AREA`
* `TODDLERS_AREA`
* `OPEN_AREA`
* `SITTING_AREA`
* `OTHER`

### [OperationType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/operation_type.py)
* `CHARGING`
* `DISCHARGING`

### [PowerState](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/power_state.py)
* `ON`
* `OFF`
* `STANDBY`
* `OUT_OF_SERVICE`
* `VARIABLE_SPEED`
* `INTERMITTENT`
* `BOOST`
* `NIGHT_MODE`
* `NONE`
* `OTHER`

### [PumpType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/pump_type.py)
* `CENTRIFUGAL`
* `OFF`
* `CIRCULATOR`
* `CONDENSER`
* `BOOSTER`
* `CONDENSATE`
* `OTHER`

### [RadiantSlabType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/radiant_slab_type.py)
* `ELECTRIC`
* `AIR_HEATED`
* `HYDRONIC`
* `OTHER`

### [RecordingTypes](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/recording_types.py)
* `BINARY`
* `LINEAR`
* `CONTINUOUS`
* `EXPONENTIAL`

### [RefrigerantType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/refrigerant_type.py)
* `R134A`
* `R410A`
* `R22`
* `R404A`
* `R1234YF`
* `R1234ZE`

### [RoomType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/room_type.py)
* `OFFICE`
* `KITCHEN`
* `BEDROOM`
* `LIVING`
* `DINNING`
* `PANTRY`
* `STORAGE`
* `LIBRARY`
* `WASHROOM`
* `RESEARCH_LAB`
* `COMPUTER_LAB`
* `LAUNDRY`
* `GARAGE`
* `INDOOR_PARKING`
* `DATA_CENTER`
* `MECHANICAL`
* `CLASSROOM`
* `COMMON`
* `LAVATORY`
* `HOUSE_KEEPING`
* `MAINTENANCE`
* `CAFETERIA`
* `FILE`
* `LOUNGE`
* `SUPPORT_SPACE`
* `STAFF`
* `ENTERTAINMENT`
* `CONCIERGE`
* `FIRE`
* `ELECTRIC`
* `MULTIFUNCTIONAL`
* `TRIAGE`
* `LOCKER`
* `JANITOR_CLOSET`
* `PHOTO`
* `READING`
* `COMPUTER_SERVICE`
* `COMMUNITY_SERVICE`
* `CONSULTATION`
* `SEMINAR`
* `SPECIALISED_CLASSROOM`
* `MAIL_ROOM`
* `BOOKSTORE`
* `STUDY_ROOM`
* `OTHER`

### [SensorLogType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/sensor_log_type.py)
* `POLLING`
* `CHANGE_OF_VALUE`

### [SensorMeasure](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/sensor_measure.py)
* `TEMPERATURE`
* `PRESSURE`
* `GAS_VELOCITY`
* `LIQUID_VELOCITY`
* `LUMINANCE`
* `CARBON_DIOXIDE`
* `NOISE`
* `CURRENT`
* `VOLTAGE`
* `GLOBAL_RADIATION`
* `DIRECT_RADIATION`
* `SMOKE`
* `OCCUPANCY`
* `DAYLIGHT`
* `AIR_VOLUME`
* `HUMIDITY`
* `OTHER`

### [SensorMeasureType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/sensor_measure_type.py)
* `THERMO_COUPLE_TYPE_A`
* `THERMO_COUPLE_TYPE_B`
* `THERMO_COUPLE_TYPE_C`
* `THERMO_COUPLE_TYPE_D`
* `THERMO_COUPLE_TYPE_E`
* `THERMO_COUPLE_TYPE_F`
* `PT_100`
* `PIEZO_RESISTIVE_PRESSURE`
* `ANALOGUE_PRESSURE`
* `PASSIVE_INFRARED`

### [SensorPVType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/sensor_pv_type.py)
* `BUILDING_INTEGRATED_PHOTOVOLTAIC`
* `BUILDING_INTEGRATED_PHOTOVOLTAIC_THERMAL`
* `OTHER`

### [SolarDistributionType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/solar_distribution_type.py)
* `FULL_EXTERIOR`
* `MINIMAL_SHADOWING`
* `FULL_INTERIOR_AND_EXTERIOR`
* `FULL_EXTERIOR_WITH_REFLECTIONS`
* `FULL_INTERIOR_AND_EXTERIOR_WITH_REFLECTIONS`

### [TriggerType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/trigger_type.py)
* `ON`
* `OFF`
* `OPEN`
* `CLOSE`
* `OPEN_CLOSE`

### [TerrainType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/terrain_type.py)
* `SUBURBS`
* `COUNTRY`
* `CITY`
* `OCEAN`
* `URBAN` 

### [UPSPhase](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/ups_phase.py)
* `SINGLE`
* `THREE`
* `SPLIT`

### [V2GMode](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/v2g_mode.py)
* `FREQUENCY_REGULATION`
* `PEAK_SHAVING`
* `ENERGY_ARBITRAGE`
* `OTHER`

### [VentilationType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/ventilation_type.py)
* `AIR_HANDLING_UNIT`

### [WaveForm](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/waveform.py)
* `SINUSOIDAL = "Sinusoidal"`
* `SQUARE = "Square"`
* `MODIFIED_SINE = "ModifiedSine"`
* `OTHER = "Other"`

### [WindTurbineType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/wind_turbine_type.py)
* `VERTICAL_AXIS_WIND_TURBINE_ON_SHORE = "VAWTOnShore"`
* `HORIZONTAL_AXIS_WIND_TURBINE_ON_SHORE = "HAWTOnShore"`
* `VERTICAL_AXIS_WIND_TURBINE_OFF_SHORE = "VAWTOffShore"`
* `HORIZONTAL_AXIS_WIND_TURBINE_OFF_SHORE = "HAWTOffShore"`
* `OTHER = "Other"`

### [ZoneType](https://github.com/ptidejteam/metamenth/tree/main/metamenth/enumerations/zone_type.py)
* `HVAC = "HVAC"`
* `LIGHTING = "Lighting"`
