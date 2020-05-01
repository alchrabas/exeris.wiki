Intents are a way to plan an action which needs to be performed in the future, only in the specific circumstances e.g. fighting tick. Every intent stored in the database has:

 - entity - who is doing the action
 - type - name of intent queue
 - priority - intents with the higher prio are processed earlier. Intents with the same prio are processed in FIFO order
 - action - serialized action that is going to be performed

Intents are used mostly to plan character's actions, but it's not restricted to Characters. Any entity in the game can have intents.

Intents for every entity are organized into multiple queues, each for every intent type. They are usually processed by processes [[progression|in the scheduler]]. Scheduler process decides whether intent should be removed or not after being processed and how many intents per entity should be processed.