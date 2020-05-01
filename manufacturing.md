Manufacturing is the main way for characters to create an entity of specific type.

Almost every item is manufacturable.
Both stackable and not stackable items are created through the Actions Menu (I'll refer to it as "build menu" because "action" has different meaning in the code internals). Build menu contains a list of RECIPES.
RECIPE is a template used to create an activity which will result in creating an item or other entity.

Internals: `recipes` table which has columns:
 - `req` - requirements per 1 piece/unit of this item, all req are floats. For example 1 gram can require 0.03 of sol to complete
 - `result` - serialized list of actions happening upon completion of the project
 - `result_entity` - entity type which should be created as a result of the project. It's automatically turned into CreateItemAction/CreateLocationAction (depending on the class of entity type), which is appended to `result`, it results in adding a pair {"materials": "all"} to CreatAction's arguments

When recipe is presented on the screen it can request displaying additional forms which are filled by the user. This data is later stored in a dict of result action that required it.

Dict of obligatory values for a most common CreateItemAction:
 - initiator, activity - injected upon finishing the activity
 - materials - dict where key is id of item (group) type and value is amount of this type needed. It's used to correctly specify "MADE_OF" entity's attribute, that is to know what materials can be returned when the item is disassembled. When finishing the activity, specified amount of items is moved from activity's MADE_OF set to created item's MADE_OF set; dict can be replaced by a string "all" to specify that all materials being in activity's MADE_OF should be moved to this item's MADE_OF attribute.
 - visible_material - a dict specifying which input item type group ID should be tracked to learn which material should be presented as used for an item. For example consider a shirt which has dict: {"visible_material": {"main": "type_cloth"}}, then cotton is added to an activity, then activity is finished and we learn that for a group "type_cloth" a material of "type_cotton" was used. It results in creating a property for a newly created Item: "visible_material" {"main": "type_cotton"} and the shirt is displayed as "cotton shirt"



Every item, both stackable and non-stackable can be subject of mass-production (producing more than one in an activity). It's controlled by 'amount' parameter in CreateItemAction

Quality
-------
Non-stackable items have quality. Quality of non-stackable item created by an activity is based on:
 - quality of mandatory tools used for an activity
 - quality of mandatory machines used for an activity
 - quality of non-stackable input items being input of an activity