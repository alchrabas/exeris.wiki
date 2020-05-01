Map shape and edges
==================

World map will be a big rectangle where position is a pair of floating-point coordinates (x - longitude and  y - latitude). It gives you absolute freedom of travel.
Map is not a globe or geoid, because it'd bring much trouble in calculating position for a little gain.
When you reach the east edge of the map, then you get "teleported" to the west edge, and vice versa.

The map consists of multiple areas (represented by polygons) which represent different terrain types and have different difficulty of being passed (or seen through). In other words: For every point (x, y) on the map there is ϱ(x, y) meaning the cost of passing one unit of distance on this area.

World will not have a point being north or south pole. Instead, top and bottom edges of the map are **south** and **north lines**.

[[images/map/mapa.png]]

It's a bit similar to civilization 1: [[images/map/civ1-earth.gif|alt="Civ 1 map example"]] [1]

It's a bit complicated, maybe the picture will explain it better how going across the edge of the map interpreted:

[[images/map/map-wrapping.png|alt="Wrapping map"]]

So there are two copies on left and right, there are two copies upside down on top and bottom which are translated by 0.5 map width to left or right.

The lands
=========

The Old and the New World - a fading continent
----------------------------------------------
In the game there are two main continents: the Old World and the New World. There are also Arctic and Antarctic ice continents, but they will be treated as part of the old world.

The **Old World** is a small land (probably an archipelago of islands) which is an initial spawning point for all the people of all language groups. There is little space for towns (probably around 30 for all language groups) and with only basic resources and some animals which make you able to construct buildings, basic tools, machines and ships. This continent is eternal.

The **New World** consists of a land (probably archipelago of bigger islands), which is much richer, has more rare and important resources and animals, but it's not eternal - once for a known period of time (eventually: 1 year) the whole New World is sunk into the ocean and disappears. Then, after some time, the brand new New World arises from the ocean - looks completely different and is uninhabited, ready to be discovered by the expeditions of explorers and adventurers.

Terrain types
-------------
Every terrain type has three parameters: visibility, land traversability, water traversability, which inform how much effort is needed to pass one unit of this terrain type (higher = easier = faster).
Every terrain type should have pros and cons.
Every mobile entity (human, vehicle) can have list of terrain types it can pass. For example big ships cannot sail on shallow water.

- **grassland**
- **forest** - lower traversability and visibility, woods. more animals
- **jungle** - low traversability and visibility, more animals
- **mountains** - low traversability
- **desert**
- **deep water** - 0 land traversability, so it won't be possible to give stuff to sb on the other side of the river
- **shallow water** - 0 land traversability


Map visible for a player
------------------------
Map should be a colorful but simple symbolic map, where terrains are marked using different colors. People and vehicles can be, for example, arrows. Locations can be points - for example small location without buildings - small, a town with buildings - bigger. Terrain map can be a raster image. Points and other stuff should be done using vector graphics added to the map in the runtime.

[[images/map/map-example.png]]

Blue arrow is you heading "up", red dot is a big location, white dots are small (building-less) locations.
You can see the position of sun during the day and moon in the night. North can be possible made visible if you own a compass or something.

"Up" doesn't mean north! "Up" is straight to the direction you are heading to. You always go(sail) up. If you are in a stationary location, then map is rotated into some direction (constant for this location) but "up" still isn't any arbitrary point.

[1]: http://www.civfanatics.com/images/civ1/earthmap.gif