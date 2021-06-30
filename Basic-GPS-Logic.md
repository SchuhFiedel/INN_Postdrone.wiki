The Basic GPS Direction Logic allows the Drone the Plot the Course from its current position to the target Position

Currently the GPS Direction Logic only allows the 2 Axis Plotting where the hight is completly ignored.

Because of Communication Problems, the Current Position is no longer read from a file, instead it is directly updated by inserting the positional data into the Directional_Navigator, this needs to be changed in the future.

The GPS Logic will be split up into several Components, a Target-Reader (interface to read data and pass it to the navigator), a GPS-Reader, Basic Navigator Objects(Allow the implementation of different Algorithms) and a overarching Navigator class that switches the Navigation Algorithm when needed.

The Direction Logic consists of: 
* GPS Direction Logic
* A Data Reader Class
[Link to Reader Wikisite](https://github.com/SchuhFiedel/INN_Postdrone/wiki/Data-Reader-Class)
* A Data Writer Class [Link to Reader Wikisite](https://github.com/SchuhFiedel/INN_Postdrone/wiki/Data-Writer-Class)
* A Altitude Controller Class