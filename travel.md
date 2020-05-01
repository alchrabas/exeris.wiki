General - common mechanics
==========================

The plan is to make land and sea travel conceptually similar to each other. It will make the code much simpler.

When you want to start travel, ~~you perform "leave location" action, which makes you able to move freely~~ you select the direction and it makes you leave the location in the next tick.
You are turned into a random direction (there's no arbitrary north etc.) and can specify to move straight for X hours (days) etc.

[[images/travel/map-example.png]]

You can also state you want to turn X degrees left or right from your current position. Turning right/left is immediate (at least for land travels).

Yet there was no idea how to travel using roads/rivers.
Now there is, it should be possible to see a signpost from a large distance and move to it. Roads will be a special rectangle of different color and with improved traversability.

Following other people, vehicles or ships
-----------------------------------------
It's possible to click "follow" on any moving object or location to follow it automatically. If you are faster you can finally catch the target and "dock" to its location.

It's done by use of [[intentions]] system

Sea travel
----------
It should be done using a ship, but there will be no technical limitations to allow swimming.
You can just sail with smaller ships anywhere to hit the coast and leave the shipdeck. It's necessary to be very close to land to dock to location-less coast. If there's already a location somewhere on the coast, then it's possible to sail to it from a farther distance.

Land travel
-----------
The same as sea travel.