Attributes are character's parameters which affect various general actions. They are more general than skills.

Planned attributes:
 * satiation (fullness, prevents eating too much)
 * hunger (if empty, then character dies)
 * strength (fighting)
 * durability (reducing/recovering tiredness, increasing speed of healing)
 * fitness (lifespan)
 * perception (LoS, various activities related to collecting)

Attributes values decrease over time. They can be increased mainly by eating food.

Increase by eating food is resolved as follows:
 * Eating food immediately adds attribute points to the queue (separate for every attribute), the amount of points is specific for food type.
 * The queue is unlimited
 * On each turn, one point for each attribute can be removed from the queue and is added to the respective attribute
 * Bonus points are added on each turn if more than one type of points are consumed from the queue
 * There is one attribute (satiation) which, when its queue is full, prohibits from further consumption

Combining foods giving different attributes gives food efficiency bonus. It can be something like that: food giving 1 strength, 10 perception is 1 * 10 = 10; 5 strength + 5 perception is 5 * 5 = 25
Food being in the eating queue is eaten automatically.

The attributes and eating system for the animals is different.
Every animal species can have different attributes, among those:
 - strength (for dogs and other combat animals)
 - durability (for horses to ride)
 - speed (for horses)
 - milk
 - wool
 - eggs
 - meat

They are eaten automatically during the animal eating tick. First every animal (when being outside) tries to eat resources e.g. grass from the ground.