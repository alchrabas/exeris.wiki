Activities are:

 - time-consuming - every activity takes some time to get result. Usually activities give result upon being completed
 - cancelable - it's almost always possible to join an activity and make "negative" work, so the activity is reverted. When it's 0% then it can be cancelled to get input back
 - never directly in location, always contained in some Item (or Character or Passage) (including temporary "under construction" item), character or passage
 - the result of an activity is an ordered list of Actions (the most prominent are CreateItemAction [CIA] and CreateLocationAction [CLA])
 - usually finishable (the result Actions are executed once the activity hits 100%)
 - can be continuous - controlled by a property (the result Actions that are executed every tick)
 - having 'damage' parameter. It increases when nobody's working and decreases when sb is. When damage = 1.0 then activity loses progress.
 - input materials used for an activity don't decay usually (read on)
 - when progress reaches 0% then input used for an activity starts to decay
 - undecided whether damaged ("old") state of activity should be visible

Example activities:

 - forging a sword
 - copying a book
 - farming
 - dragging people/items
 - ~~fighting~~

Requirements - a JSON document with the following (optional) keys:

 - input - dict of items and materials needed to be used for this activity. Specific type or a group can be specified. Exactly one type of material needs to be used to fulfill a single requirement (the used type is remembered),
     - example: *{"group_wood": {"needed": 200, "left": 150, "used_type": "type_oak_wood"}}, "type_iron": {"needed": 20, "left": 10, "used_type": "type_iron"}, "group_fruit": {"needed": 100, "left": 100}}*
 - mandatory_tools - item of specified type/group that need to be in inventory of every worker to make him able to make progress,
     - example: *"mandatory_tools": ["group_axe", "group_pickaxe"]*
 - optional_tools - non mandatory item of specified type/group that need to be in inventory of a worker to increase the progress,
     - example: *"optional_tools": {"group_hammer": 0.2, "type_screwdriver":  0.1}*
 - mandatory_machines - item of specified type/group that need to be in the same location as the parent of the activity
 - optional_machines - non mandatory item of specified type/group that need to be in the same location as the parent of the activity to increase the progress,
     - example: *"optional_machines": {"water_barrel": 0.2}*
 - targets - list of entities (referenced by ID) that need to be in the same location, activities are usually attached to their target,
     - example: *"target": [1123, 5426]*
 - targets_with_property - list of entities (referenced by ID) that need to be in the same location and have the specific property to make any progress,
     - example: *"target_with_property" {1124: {"locked": false}}*   - can be used to require having door unlocked to be able to disassemble them peacefully
 - skills - minimum level of skill of specified type needed by the best worker to make progress (ther people can be weaker, as they are supervised),
     - example: *{"skill_carpentry": 0.3}*
 - min_people - minimum number of people working on an activity to make any progress (might be complicated)
 - max_people - maximum number of people allowed to join this project
 - excluded_by_entities - list of maximum allowed numbers of other items (or other entities) allowed to be in THE SAME location. Checked every tick to make sure two items are not produced at the same time. Can be used to specify maximum number of itself. (No groups are currently supported)
     - For example building an item of type "type_farm" can have *"excluded_by_entities": {"type_farm": 4}*  - to not allow more than 4 farms per location
 - required_resources - list of resource (ItemType) names. **All** of these must be available in the area to fulfil the requirement
    - example: *["coal", "wood"]*
 - location_types - list of location type names. Location of the activity must be **any** of these to fulfil the requirement (No groups are currently supported)
    - example: *["hut", "yurt"]*
 - terrain_types - list of terrain type names. **Any** of these terrain areas must be in position of RootLocation of the activity
    - example: *["grass", "beach"]*

There are also checks performed only once, when turning recipe into activity:

 - permanence: *True* - When set to true then RootLocation of activity must be or be able to become permanent (which means there are no other permanent locations near)