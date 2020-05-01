All time-based progression in the game is done by a special permanent server process called **scheduler**.
It's a python script with an event loop and a queue, which executes the tasks one after another.
Server process can execute both one-time and periodic tasks. After a periodic task is executed, then it is added again to the scheduler's queue.
It's possible to schedule a task at the specified time. When the time comes, then this task is executed.

Scheduler doesn't guarantee to avoid starvation when one task is executed indefinitely or scheduled to be run again right after being finished.

Planned task types (general)
============================
Time task - executed for example once for hour. It updates day and hour stored in the database, where it also saves the current UNIX timestamp. Exact time in the game is based on this saved time and number of seconds that have passed since the last Time Task
Work progress task - (production + travel) processing all *Work* intents once for a few (probably 5) minutes, updates progress of the activities and manage completion of result for finished activities, it also checks if the human (or ship/vehicle controlled by a human) is still able to sail and updates their position if possible
Fight progress task - end of turn in combat, executed every 2 hours for a single fight
Decay task - decay of stackables and non-stackables
Eating task - eating and death of starvation