
# The district
![photo district](https://github.com/GuillaumeDeterville/monsiteweb/blob/main/district.png)

The district description starts with a Tag District. The district contains all geometrical and physical information about the buildings in it. It is in the district tag that all the information can be found. It is a set of buildings. The District tag can contain at least 2 buildings and can be as big as a city. There are too many tags in the District to put them on this page. They are therefore dispatched in the following pages: 



### Example 

`<District>`

It is followed by far field obstruction profile, wall types, all building and finally ground surfaces.


# Far Field Obstruction profile
In each Tag District there is a Tag FarFieldObstructions that contains the Far Field Obstructions as directions given by Points in azimuth and elevation.

### Example 
`<FarFieldObstructions>
<Point phi="0.0" theta="2.0"/> <Point phi="10.0" theta="2.0"/> ...
<Point phi="350.0" theta="2.0"/> <Point phi="360.0" theta="2.0"/> </FarFieldObstructions>`

It defines a profile every 10° in azimuth with an elevation of 2° for the obstruction.

# Wall, roof and ground types 

In each Tag **District** there are as many Tags **Composite** as necessary for the simulation. Each composite contains the physical information about the walls, roofs and grounds: the layers from outside to inside and for each layer the thickness, thermal conductivity, specific heat and density.
