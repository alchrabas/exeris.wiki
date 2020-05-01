Actions
-------
Every operation performed by a character (or anything else) that affects the world is represented by an Action. AbstractAction is an abstract class being the top of actions hierarchy.
Actions are serializable (represented as a two-element list: \[full module path to class, dict being kwargs for this action]).
Character actions are subclassing Action. Character who performs the action is called *executor*. Actions can be executed as a result of Activity. Such actions don't require any specific Character as executor and are subclassing class ActivityAction.
Actions are executed by calling `AbstractAction.perform`. Subclasses should override `AbstractAction.perform_action`.
Every action should check preconditions (possibly raising exceptions), perform some changes and create an event. No transaction handling inside of an action is allowed - it can be a part of a more complicated process. Savepoints are allowed, but they need to be commited/rollbacked inside of the action code.


Existing Character Actions:
---------------------------------------
DropItemAction
TakeItemAction
GiveItemAction
AddEntityToActivityAction
EatAction
SayAloudAction
SpeakToSomebodyAction
WhisperToSomebodyAction
JoinActivityAction
MoveToLocationAction
ToggleCloseableAction
DeathAction
DeathOfStarvationAction
DeathOfDamageAction