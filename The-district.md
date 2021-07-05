
# The district
![photo district](https://github.com/GuillaumeDeterville/monsiteweb/blob/main/district.png)

The district description starts with a Tag District. The district contains all geometrical and physical information about the buildings in it. It is in the district tag that all the information can be found. It is a set of buildings. The District tag can contain at least 2 buildings and can be as big as a city. There are too many tags in the District to put them on this page. They are therefore dispatched in the following pages: 



### Example 

`<District>`

It is followed by far field obstruction profile, wall types, all building and finally ground surfaces.


# Far Field Obstruction profile
In each Tag District there is a Tag FarFieldObstructions that contains the Far Field Obstructions as directions given by Points in azimuth and elevation.

### Example 
`<FarFieldObstructions> `<br>`
<Point phi="0.0" theta="2.0"/> `<br>`
<Point phi="10.0" theta="2.0"/> `<br>`
<Point phi="350.0" theta="2.0"/> `<br>`
<Point phi="360.0" theta="2.0"/> `<br>`
</FarFieldObstructions>`

It defines a profile every 10° in azimuth with an elevation of 2° for the obstruction.

# Wall, roof and ground types 

In each Tag **District** there are as many Tags **Composite** as necessary for the simulation. Each composite contains the physical information about the walls, roofs and grounds: the layers from outside to inside and for each layer the thickness, thermal conductivity, specific heat and density.

### Example 

`<Composite id="7" name="Bale_1946-1960">`<br>`
<Layer Thickness="0.02" Conductivity="0.87" Cp="1100.0" Density="1800.0"/>`<br>`
<Layer Thickness="0.2" Conductivity="1.0" Cp="1000.0" Density="1600.0"/>`<br>`
<Layer Thickness="0.06" Conductivity="0.3529" Cp="1000.0" Density="1.2" NRE=”41” GWP=”200” UBP=”33”/> `<br>`
<Layer Thickness="0.04" Conductivity="1.0" Cp="1000.0" Density="1600.0"/>`<br>`
<Layer Thickness="0.01" Conductivity="0.58" Cp="900.0" Density="1200.0"/> `<br>`
</Composite>`

It defines a composite referred by the id number 7 which contains 5 layers and can be used for a Wall. The NRE contains a value for the Non-Renewable Energy (MJ/kg) content of the material, the GWP a value for the Global Warming Potential (kgCO2/kg) of the material, and the UBP (points/kg) a value for the eco-points.

### Another example 

`<Composite id="8" name="Asphalt Road">`<br>`
<Layer Thickness="0.025" Conductivity="0.75" Cp="920.0" Density="2360.0"/> `<br>`
<Layer Thickness="0.02" Conductivity="0.5" Cp="828.0" Density="1300.0"/> `<br>`
<Layer Thickness="0.1" Conductivity="0.7" Cp="936.0" Density="1800.0"/> `<br>`
<Layer Thickness="0.85" Conductivity="3.4" Cp="936.0" Density="2200.0"/>`<br>`
</Composite>`

It defines a composite referred by the id number 8 which contains 4 layers (asphalt, sand, gravel, molasse) that can be used for a Ground.

Finally, a composite for a Roof or Ground can be simplified by giving only the corresponding U-value. The following example illustrates this last element:

`<Composite id="9" Uvalue=”0.2” name="Minergie">`



