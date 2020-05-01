There are **normal locations** and **root locations**. Only **root locations** have X and Y coordinates.
Every [[entity]] \(item, activity, character) must always be in a location (normal or root - doesn't matter), but it could be indirectly (e.g. activity in item in location).
Every **normal location** must be located in a **normal location** or a **root location**.
Root locations are divided into permanent and temporary ones, but the division is dynamic and not stored anywhere. RL is considered to be permanent when there's at least one fixed location or item in it. Being dynamic is not visible and doesn't affect most of the things.
When somebody starts a travel then is moved to a (temporary) root location which moves as the travel progresses. When character comes to another root location then temporary location disappears.

Every temporary root location is a container for one vehicle, ship or person (these are the ones that can move) or a combination of vehicles (train, horse and a wagon, two ships during the boarding).
Every root location can store any number of items. Root location disappears if it's empty.

Seeing and having some entity in range is usually based on distance between our character's and entity's root locations. It usually doesn't matter if it's the same or other root location.
It's possible to limit building the buildings to permanent root locations, so for example only tents and fireplaces can be built in temporary root locations.

Locations contained in the root location form a graph.