# The header 

Each Climate File (in .cli format) starts with a header that contains the city, and its geographical position.

### Example 

`Basel 47.55,7.583,316,1`

It defines Basel’s latitude, longitude, altitude and meridian (in hours positive in the east direction). 

## The meteorological data 

Each Climate File contains meteorological data for a year, organized by day, month and hours. It comprises the following information: 

|    |      name     |  units |
|----------|:-------------:|------:|
| d |  day |  |
| m |    month   |    |
| h | hour |     |
| G Dh | Diffuse horizontal irradiance |    W/m2 |
| G Bh | Beam normal irradiance  |    W/m2 |
| Ta | Air temperature |    °C |
| Ts | Soil Temperature |    °C |
| FF | Wind speed |    m/s |
| DD | Wind Direction |    ° |
| RH | Relative Humidity |    % |
| RR | Precipitation |    mm |
| N | Nebulosity |    Octas |

