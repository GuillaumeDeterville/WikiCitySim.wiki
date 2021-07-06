# The District Energy Center 

The tag DistrictEnergyCenter must have as attributes its unique “id” number, and parameters of its heat transfer fluid : the heat capacity “Cp” in J/(kg*K), its mass density “rho” in kg/m^3 and its dynamic viscosity “mu”. For now, one can choose the dynamic viscosity among either “0.0004” or “Vogel-Fulcher-Tammann” options, which correspond to a constant value of 0.0004 Pa*s and the Vogel-Fulcher-Tammann empirical formula for water which depends on temperature.

### Example 

`<DistrictEnergyCenter id="8" Cp="4180" rho="990" mu="Vogel-Fulcher-Tammann"> `<br>`
</DistrictEnergyCenter>`

It defines a district energy center with an id of 8 and a heat-transfer fluid of 4180 J/(kg*K), 990 kg/m^3 and a dynamic viscosity following the Vogel-Fulcher-Tammann empirical formula for water.

## TermalStation

Each DistrictEnergyCenter must have one or more thermal stations. They are defined with the tag ThermalStation which are child elements of the DistrictEnergyCenter. The first two attributes of a ThermalStation are “beginDay” and “endDay” which define when the energy conversion unit is turned on. For example beginDay=”2” and endDay=”364” means the energy conversion unit is turned on from Jan 2nd to Dec 30th. Then attribute “linkedNodeId” contains the id of the ThermalStationNodePair that it is connected to. Finally attribute “type” has possibilities “simple” and “seasonalStorageHeating”. The “simple” type can only produce heat or cold.

### Example 

`<ThermalStation beginDay="2" endDay="364" linkedNodeId="4" type="simple"> `<br>`
</ThermalStation>`

The “seasonalStorageHeating” type can be used with prosumer substations and can store solar thermal heat in its seasonal storage. The “seasonalStorageHeating” type requires another attribute “kvMax” in m^3/h which describes the valve’s maximal flow coefficient when in storage mode. This type also requires a child element “Storage” to describe the storage tank.

## Storage

The Storage has attribute “type”, with only one possibility implemented so far called “simple”. The “simple” type needs attributes “initialTemperature” which describes the storages’s temperature at the start of the simulation in degrees Celsuis and “heatCapacity” in J/kg.

`<Storage type="simple" initialTemperature="30" heatCapacity="10000000000"/>`

### Example 

All thermal stations need child elements “Pump”, “TemperatureSetpoint”, “PressureSetpoint” and an energy conversion unit.

`<ThermalStation type="simple" beginDay="1" endDay="365" linkedNodeId="0"> <Pump ... />
<TemperatureSetpoint ... /> <PressureSetpoint ... />
<Boiler Pmax="200000" eta_th="0.95"/>
</ThermalStation>`

## Pump

The Pump has attribute “efficiencyPump”, a number between 0 and 1 describing the ratio of hydraulic power given to the fluid over the electrical power consumption. Then attributes “n0” in
 
rotations per min, “a0” in Pa, “a1” in Pa*s/kg and “a2” in Pa*s^2/kg^2 describe the performance of the pump to increase pressure (see Pierre Cognet’s Master Thesis for further explanations).

`<Pump efficiencyPump="0.6" n0="1000" a0="1247180" a1="-1640.236" a2="-0.00016031"/>`

## TemperatureSetPoint

The **TemperatureSetpoint** has a “type” attribute which is among the possibilities “constant”, “affine” and “affineWinterConstantSummer”. The “constant” type needs a “targetSupplyTemp” attribute in degrees Celsuis.

`<TemperatureSetpoint type="constant" targetSupplyTemp="80"/>`

The “affine” type needs attributes “lowExtTemp”, “highExtTemp”, “lowExtTempSupplyTemp”, “highExtTempSupplyTemp” all in degrees Celsius.

### Example 

`<TemperatureSetpoint type="affine" lowExtTemp="-10" highExtTemp="15" lowExtTempSupplyTemp="90" highExtTempSupplyTemp="75" />`

Outputs 90°C when the exterior temperature averaged over the last 24h is below -10°C, outputs 75°C when the exterior temperature averaged over the last 24h is above 15°C, and between these two exterior temperatures it is affine. The “affineWinterConstantSummer” type is similar to affine but needs two more attributes “startSummerTempThreshold” and “endSummerTempThreshold” in degrees Celsius. In summer mode, the temperature setpoint is at a constant value of highExtTempSupplyTemp. To go from winter to summer mode the average exterior temperature must go over the startSummerTempThreshold, and to exit summer mode, it must go below endSummerTempThreshold.

## PresureSetPoint

The PressureSetpoint has a “type” attribute which is among the possibilities “constant” and “affine”. The “constant” type needs a “targetPressureDiff” attribute in Pascal.

`<PressureSetpoint type="constant" targetPressureDiff="200000"/>`

The “affine” needs at least two of attributes “massFlow1”, “massFlow2”, “massFlow3”, etc, in kg/s and at least two of attributes “pressureDiff1”, “pressureDiff2”, “pressureDiff3”, etc, in Pa. One must have massFlowi<massFlowj if i<j. These points define a function affine by parts. For a mass flow through the thermal station below massFlow1, the pressure setpoint is pressureDiff1. For mass flows above massFlowsN (where N is the max value inputed), the pressure setpoint pressureDiffN. Between these values, the function is affine by parts connecting these points.

### Example 

`<PressureSetpoint type="affine" massFlow1="1.375" massFlow2="2.75" massFlow3="17.6" massFlow4="32.45" pressureDiff1="180000" pressureDiff2="250000" pressureDiff3="390000" pressureDiff4="480000"/>`

## Boiler 









