* attack - starting combat against other character
* combat - fight between two groups
* hit - action on combat tick which results in inflicting damage to one of foes
* ally - member of the same group in combat
* foe - member of the opposite group in a combat
* entity - any character, item, activity, location in the game. Generalization over all these classes
* class - represented by subclass of `Entity` in python and subtable of `entities` in Postgres. examples: [character, item, activity, location]
* achievement - a task for player with specific prerequisites and rewarded by dialog with "achievement unlocked" info
* intent - an action of specific type (which is used as a tag for scheduler process, e.g. "travel") whose execution need to be delayed until some specific event happens, e.g. till next fighting tick
* event - it can mean "event" in general meaning (when something happens) but usually it's in-game event which is visible as a message on events page for all people in proximity (varies for every event type)
* process - action which is scheduled and executed only in the scheduler. Scheduler is able to execute actions which aren't processes, so it's just to keep things explicit
* character - alive or dead; alive characters are the only entities directly controlled by player
* property - a special feature/characteristic of a specific entity or entity type in the game. It consists of name and JSON data
* property-method - some properties allow for calling property-specific methods, which are kinda dynamically patched into the specific entity object. E.g. property "Edible" gives method "eat"
* group - a special `EntityType` which represents a list of concrete `EntityType`s. It affects quality. It can be hierarchical. For example "group_hammers" can contain types: "stone_hammer" and "iron_hammer".