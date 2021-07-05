# The Building

The Tag **Building** starts with an identification string, an internal air volume, an infiltration rate, a minimum temperature, a maximum temperature and if the building should be thermally simulated or not.
###  Example

`<Building id="buil34" Ninf="0.4" Tmin="21.0" Tmax="26.0" BlindsLambda=”0.2” BlindsIrradianceCutOff=”100” Simulate="true">`

It defines the building identified with the string "buil34", an infiltration rate of 0.4 volume per hour, a minimum set point temperature of 21°C, a maximum set point temperature of 26°C, an irradiance cut-off for the automatic blinds to 100 W/m2 with a smooth transition (λ=0.2) and a thermal simulation tag set to “true”.

The tag **building** contains also information about the heat, cool and domestic hot water (DHW) tanks that are in between the energy conversion systems and the space heating, cooling and domestic hot water demands.

### Example 

`<HeatTank V="0.01" phi="20.0" rho="1000.0" Cp="4180.0" Tmin="30.0" Tmax="35.0" Tcritical="90.0"/> `<br>`
<DHWTank V="0.2" phi="20.0" rho="1000.0" Cp="4180.0" Tmin="50.0" Tmax="70.0" Tcritical="90.0" Tinlet="5.0" />`<br>`
<CoolTank V="0.01" phi="20.0" rho="1000.0" Cp="4180.0" Tmin="5.0" Tmax="20.0"/>`

They are three tanks of 0.01 m3 of a liquid of density 1000 kg/m3, specific heat of 4180 J/(kg K), the thermal losses of the tank are of 20 W/K, the requested temperature range is between 20°C and 35°C and then 90°C as the critical temperature for the heat tank, 5°C and 20°C for the cool tank and the range is between 50°C and 70°C with a critical temperature of 90°C for the DHW tank and its inlet temperature of the water is given as 5°C.



