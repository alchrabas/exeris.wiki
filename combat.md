Basic ideas
-----------
1. Combat is an [[intents|intent]]
2. You can attack somebody (=start a fight) to immediately enter the combat or you can propose a sparing to fight only when somebody else accepts
3. Combat can happen between exactly two groups, each having at least one participant
2. Character can take part in no more than one combat at the same time
4. Sparring is always 1v1 (or not? Maybe it'd be exploitable?).
4. Character can be in party with other characters. Party members automatically follow the leader during the travel.
5. When you attack somebody being in party, then everyone in party join and help the attacked party member
6. When you are in the party and attack somebody, then other party members don't automatically join the combat. (maybe there should be an exception for a leader?)
6. Turn-based, a tick happens every 3 hours or so. Every turn you can select aggressive/defensive/runaway stance. Some damage is inflicted, some chance to stop the combat
7. Tick is the moment when all the positions, stances etc are recalculated and every character can make a hit or have a chance to withdraw.
8. The time between the attack (beginning of the combat) and the first tick is longer, e.g. 6 hours, to give attacked people a chance to react.
9. Character take part in a fight until they are too far away from any of the opponents or they successfully withdraw. When a character is defeated then isn't removed from a fight. It's to *avoid an exploit* when a third group of fighters could wait during the battle and 'pick' wounded combatants one by one.

Q&A
---
1. Should combat be based on on-map-position? Yes and no. You can fight only when being in range, but the exact distance doesn't matter.
2. Difference between melee and ranged weapons? Should ppl with ranged weapon be considered as protected by warriors? Yes and yes.
3. What should happen when somebody being in the fight tries to hide in the building? Idk, but it's not **that** big problem, because being hidden in building doesn't give you much advantage in a fight, except being safe for a few days.
4. What role should horse fighting play? It should be possible to get the charge bonus (with a polearm?) and be countered by spears.
5. Should fortifications matter? Yes, but I have no idea in what way.

Advanced ideas
--------------
1. During the combat tick for every combatant it's evaluated how many opponents are within range. Exactly one target is selected to be hit.
2. The target is selected randomly, but with the following criteria:
  - when you have melee weapon and you see opponents with melee and ranged weapons, then opponent with melee weapon is hit
  - it doesn't matter if you have a ranged weapon
  - ranged weapon can miss more often
  - character that has chosen 'withdraw' stance has lower chance to be selected as target  
3. The hit almost never takes 0 damage. It shouldn't be possible to be invincible even with a good armor and defensive stance.
4. Range of attack is not different for ranged/melee weapons. Otherwise a horse archer could attack a warrior and keep running away, so a warrior would be attacked but couldn't ever retaliate, because of being too slow.
5. Range of attack for melee and ranged is always equal, but there are situations where use of melee weapons is completely impossible, but it's still possible to use a ranged weapon. E.g. two separate ships on sea, opponent on the other side of the river or maybe people in a tower.
6. It's impossible to immediately unequip weapon/armor and equip a different one. If you try to equip something, then this action is queued and happens right after the nearest combat tick.
7. The same should apply to eating healing potions and other actions that significantly affect combat abilities

Code organization
-----------------
A table 'combat participants', which stores:
 - character (or activity)
 - side supported
 - stance (offensive, defensive, withdraw)

~~When a character joins a fight, then a new **marker activity** is created and it's stored inside of a character participating in a fight.~~ This marker activity isn't progressed by scheduler, it's just to be referenced by 'combat participants' and occupy the fighter.
Question: Maybe this activity is unnecessary? **Yes, it is unnecessary.** Intent will be used instead.

People are removed from a fight only during the fighting tick. They don't immediately leave a fight even if they don't see any opponents because of travel. -> It must be impossible to remove this intent manually.

Example
-------
Currently just a picture in Polish (early draft):

[[images/combat/20160208_024920.jpg|alt="Combat example - in Polish"]]


Exploits
--------
1. It's necessary to have an opponent in range and the first hit happens 6 hours after starting a fight, so when opponent can travel much faster then they are never hit at all, because the combat ends before the first turn. Even more possible when somebody hides in a building.
2. When not all characters are on the same position, then it's possible that enemy group see only a single fighter and all focus on this one (so it's not random). It can be avoided by auto-following the party leader so everyone is in exactly the same position.
3. What happens when 2 groups in a single big combat move away so they become two separate combats? Should they still be treated as a single combat internally? Isn't it exploitable when you attack a thief (so join a fight) and when you are chasing him away you come across a big fight where thief was one of participants? This way you are forced to take part in a battle.
4. It's possible to take part in only a single fight at the moment, so wouldn't sparring with wooden swords be a way to be completely safe against normal attacks? Proposed solution -> when somebody attacks any of sparring partners then sparing is immediately removed (but it was said earlier that combat (including sparring) can be removed only during combat tick...)