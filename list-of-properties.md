Properties are special capabilities and abilities which can be given to every [[entity]] in the game.
Every property consists of name and JSON with the details. Some key-value pairs in details can be optional and default value is used if one is missing.

List of properties. Value after "|" means default value if this optional key-value pair is missing.

1. Readable {"max_length": 300, "allowed_formats": [models.TextContent.FORMAT_MD]}
2. Storage {"capacity": 500}
4. Closeable {"closed": false}
5. DynamicNameable {}
6. Enterable {}
7. Skills {"carpentry": 1, "farming": 2, ...}
8. Edible {"states": {"satiation": 3, "strength": 1, "durability": 2, "fitness": 3, "perception": 4}}
9. Healing {}
10. VisibleMaterial {"main": "cotton"}
11. InvisiblePassage {}
12. LineOfSight {"base_range": 10}
13. AffectLineOfSight: {"multiplier": 3}
14. Mobile {"speed": 1, "traversable_terrains": [models.TRAVEL_LAND]}
16. PreferredEquipment {main.EqParts.BODY: 8325}
17. Equippable {"eq_part": main.EqParts.BODY, "disallow_eq_parts": [main.EqParts.WEAPON, main.EqParts.SHIELD] | []}
18. Fighting {"attack": 10, "ranged": false | false}
19. Animal {"dead_type": "dead_sheep"}
20. EdibleByAnimal {"states": {"satiation": 1, "milk" 2}, "eater_types": ["herbivore"], "terrain_types": ["grassland", ...]}
21. Domesticated {"trusted": {"123": 0.4}} -- details in EntityProperty
22. Tamable {"domesticated_type": "stallion" (optional)}
23. Lockable {"locked": true, "lock_id": "ABBA"}
24. KeyToLock {"lock_id": "ABBA"}
25. LockBreaker {...}
26. Combatable
27. LimitedSpace {"max_weight": 1000, "can_be_modified": True|False, "can_be_modified_by_equipment": True|False}
28. IncreaseSpace {"increase_value": 100}
29. IncreaseSpaceWhenEquipped {"increase_value": 100}
30. Signature {"value": "ABBA"}
31. MemberOfUnion {"union_id": 123, "priority": 1}
32. BeingMoved {"movement": [10, 0], "inertia": [3, 2], "target": 2}
33. Bindable {"to_types": ["alive_character", "mare"]}

### Animals properties
Animal:
```python
{
    "dead_type": dead_cow_type.name,
    "type_resources": {
        milk_type.name: {
            "initial": 0,
            "max": 30,
        },
        beef_type.name: {
            "initial": 40,
            "max": 80,
        },
    },
    "can_lay_eggs": True,
    "laid_types": ["snake_eggs"],
    "resources": {
        "milk": 0,
        "beef": 40,
    },
}
```

Domesticated:

```python
{
    "type_resources_increase": {
        "milkiness": {
            "initial": 0,
            "affected_resources": {
                "milk": 0.1,
            },
        },
        "fatness": {
            "initial": 0,
            "affected_resources": {
                "beef": 0.1,
            },
        },
    },
    "trusted": {},
    "resources_increase": {
        "milkiness": 5,
        "fatness": 1,
    },
}
```