Destruction of items
--------------------
Almost all entities in the game are meant to be destroyable. To be able to destroy the item it must have entity type property "Destroyable".
It needs to specify time needed. It can (optionally) specify tools, machines, returned materials, success chance


Decay of non-stackables
-----------------------
Every item has **damage** attribute. It starts with 0.0 for a brand new item and slowly increases every day. When it reaches 1.0 then the item crumbles and disappears (maybe leaving a few percent of input materials). The item is denoted as "damaged" when damage reaches some threshold, probably 0.7.



Decay (degradation) of stackables
-------------------
Every stackable should be able to decay. Stackable decay will be turned on only for edible materials (and maybe its ingredients).
Every stackable should have a type-specific lifetime (as property) after which it starts to decay.
Then it slowly decays.
Taiga task: https://tree.taiga.io/project/greekpl-exeris/us/24
It should be possible to stop decay for the expense of using some ice-fueled freezer. It's to discourage from keeping low-quality stuff. (may be introduced in the future)
It needs to be considered if having invisible decay state wouldn't be deadly for any trade (you don't know if trader is selling you old stuff - but it might make it necessary to rely on more expensive but trusted seller)


### The reasoning behind decay
People like to hoard and accumulate the wealth: both high-quality items and resources. People don't like to destroy things, so amount of items, resources, buildings etc would rise indefinitely. That's why the mean of automatic wealth reduction is needed.
That's why items will decay and require materials to be repaired. The same goes for buildings and machines.

Material-based repairs are to create a constant demand for getting specific resources. So no resources will be 'useless' because of being needed just once to build a few machines.

But there exists no tool made of carrots or potatoes, so food cannot be consumed this way. They can only be eaten or further processed to be eaten, while farming (production) need to be much higher than amount eaten to not make playing a nightmare. So people would be able to hoard carrots indefinitely so they would do it (don't say they won't, nobody will trust you).
It would remove an important aspect of the game - seasonal shortages of resources which would encourage to trade, cooperation and rivalry. Exploration is going to be important part of the game and getting enough food for a travel should be a task requiring work and good planning, not just taking 20000 potatoes from the town storage which were waiting there for millennia.