Resources gathering is, in fact, a sub-group of [[manufacturing]].

It's a kind of activity which, when finished, produces a certain amount of stackable items. Usually it requires the resource to be available in the area.

The resources that can be gathered are organized into **resource areas**. Every area has finite resource pool (amount) available at the moment. When all resources in the pool are gathered then gathering activity yields no result.

*Important:* No data about gathering parameters is bound to ItemType. It's not item type that needs to be specified, it's **a specific gathering method** (represented by a recipe).


## Resource pool
It's hard to decide how resources should be distributed across the resource area. Having one big resource area with one "global" pool sounds risky, for example for a giant jungle - nobody will ever consume all the resources despite of staying in one place. So big resource area needs to be partitioned.

## Organization of resource areas
Every resource area is a single circle with center in position (x, y) and radius R. Every single area stores also info about:
 - resource_type - item_type which is a resource to be gathered in the position
 - efficiency - how quickly the resource can be gathered
 - amount - how much of resource is available in the pool
 - max_amount - how much of resource can be available after it fully recovers

[[images/resources-gathering/punkty-surowcowe-final.png]]

### The details
Common resources have big radius and resource points are positioned close to each other, so the area where you can gather them is huge. For rare resources (e.g. gold) the radius is small. Some resource gathering recipes aren't available until they get discovered. No resource should have radius smaller than minimum distance between two permanent locations - otherwise some resource areas would be inaccessible.

When a character gathers resource in proximity of two or more resource points, then average efficiency is used and the pool of all the resource points is decreased proportionally.
*Example:* when being in proximity of resource with efficiency 10 and 20, then character gathers (10 + 20) / 2 = 15 pieces, the first resource pool is decreased by 5 and the second by 10.

.

.

.

## Previous ideas for resource areas (outdated)

[[images/resources-gathering/siatka-surowcowa.png|alt="Resource pool grid"]]

(the comment is: "it's worth gathering on the position of red point).

[[images/resources-gathering/punkty-surowcowe.png]]

A few resource points with gradually decreasing efficiency of gathering from this area. It's also limited by a big resource area.
It's too complicated.