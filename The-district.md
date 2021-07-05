
# The district
![photo district](https://github.com/GuillaumeDeterville/monsiteweb/blob/main/district.png)

The district description starts with a Tag District. The district contains all geometrical and physical information about the buildings in it.

### Example 

`<District>`

It is followed by far field obstruction profile, wall types, allv building and finally ground surfaces.


# Far Field Obstruction profile
In each Tag District there is a Tag FarFieldObstructions that contains the Far Field Obstructions as directions given by Points in azimuth and elevation.

### Example 
<FarFieldObstructions>
<Point phi="0.0" theta="2.0"/> <Point phi="10.0" theta="2.0"/> ...
<Point phi="350.0" theta="2.0"/> <Point phi="360.0" theta="2.0"/> </FarFieldObstructions>
