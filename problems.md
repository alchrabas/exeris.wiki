## ~~Locks and unique identifiers~~ FIXED
Currently every entity can have a single unique identifier. Unique identifiers are meant to be used for: 
 - locks and keys
 - coin presses
 - any other items that should guarantee identification
Current implementation (storing ID in an EntityProperty UNIQUE_IDENTIFIABLE) that there can be exactly one identifier per entity. So if there is an entity which is a locked coin press, then the lock ID and the press ID (which affects coins) must be the same. It's not a problem by itself, but implementation of locks requires that destroying one and recreating it alters the lock ID (so old keys won't fit), while press ID should stay the same.

Solution: store unique identifiers in a separate table (to have list of used ones) and make unique ID property-specific.

## How to get weight of a ship including its cabins
Locations are independent of each other because there's no hierarchy, so it's not easy to get weight of all contents in a vehicle to affect speed. It's not enough to get weight of a RootLocation, because in case of boarding contents on every ship are considered separately