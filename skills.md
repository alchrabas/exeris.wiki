**Skills** are implemented as a set of numerical values to each character which can influence game behavior.

Description:
 * Each skill value is a number (`float`). 
 * Skills are named (string key) and are hierarchical. For example, *sword* skill is a subskill of *fighting*. Two-level hierarchy (*generic* and *specific*) is planned.
 * Only *specific* skills are directly used in game, so nothing in game needs *fighting* skill value directly.
 * When reading (using) skill value, values of parent skills are added to it, ex. character with `fighting=0.5, sword=1.0` has an effective sword skill of 1.5
 * Skills have maximum values, different for generic and specific skills.
 * Skills are gained linearily, the formula for their impact is computed for their usage in other parts of the system.
 * Generic skills are gained when their subskills are gained, but slower (multiplier to be determined). 
 * Values of subskills "max out" earlier than generic skill values. This does not cause the generic skill to stop increasing, so characters do not need to fight with many types of weapons to "max out" their fighting skill.
 * Skill definition may be in the code, as some of them are to be used in very "custom" places in the game.

skills:
 - combat: archery, polearm fighting (spears, horses + lance), sword fighting, axe fighting, shielding, unarmed combat, blunt weapons fighting
 - metallurgy:
 - crafting:
 - sewing
 - cooking:
 - mining:
 - foraging:

 in [0, 1], upper levels gain slower, but are independent
 [0, q]

based on:
 - morrowind, daggerfall, heaven&hearth, mount&blade

2 tiers:
 - general - "metallurgy"
 - specific - "swordsmith"
 - skill of a character - dict where skill name is a key and float value is a value
 - types of skills - necessary in code, represented as specific-general pairs