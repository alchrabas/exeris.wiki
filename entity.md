Existing entity types
---------------------

1. Item
2. Character
3. Activity
4. Location
    - Root location
5. Passage (between two locations)
6. Terrain Area


Items
-----
Items are the most common form of entities. Every item has weight and can have specific actions.
The two main groups are: portable and fixed items. Portable group is split into stackable and not stackable items.
Every item has column `parent_entity_id`, which is a foreign key to another entity. It's used to create tree-like hierarchy of objects. Every `parent_entity` is interpreted together with `role` column, which specifies what's kind of inclusion is actually represented by the relation.

Item can physically **BE IN** another entity, which means the item is:

 * inside of item (stored inside)
 * inside of character (in inventory)
 * inside of location (on the ground)

Some entity can also be **MADE OF** the other item. It's kind of magic relation which helps in keeping entities' history, for example by remembering what items were used to build another item. It can be:
 * inside of an item (items used to manufacture it)
 * inside a location (again, items used to manufacture it)


Activities
----------
Activities cannot be magically contained in the location. Their `being_in` attribute must be one of the following:
 * inside of item (working on item [build, improve, crop field, work on anvil])
 * inside of character (working on character [heal])
 * inside of passage (destroying the door)
Their role is always **BEING IN**.


Entity properties system
========================

All the entities special behaviour is maintained by giving special properties to entity or entity type. Having property of specific type can mean holding entity-specific or type-specific data (stored in the database as JSON) and giving access to property-specific methods.

New property types are defined in module exeris.core.properties as subclass of PropertyType decorated by @property_methods. Each method made available by having this property is decorated with @registered function. These methods are stored in a global registry and are accessible for entities having property of name specified in a special field `__property__`. Please note these methods have entity as their first argument instead of self.
```
@property_methods
class TakeablePropertyType(PropertyType):
    __property__ = "Takeable"

    @registered
    def take(entity):
        print("hello", entity.weight)
```
This example shows definition of Takeable property which adds one method `take`. Please note registered method names should be globally unique (otherwise two properties giving access to a method with the same name should be mutually exclusive, but it'd be hard to guarantee).

List of properties -> [[list of properties]]