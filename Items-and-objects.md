This section will discuss all items which are present in T-Stax. An item is a phenomenon within T-Stax which is able to be picked up by the player, excluding players themselves. Objects are a phenomenon which are not able to be picked up, but have some additional logic behind them compared to regular blocks.

# Items
In this section, all the items within T-Stax will be discussed. All items inherit from a general script called `item.gd` which contains the Item class. The item class itself inherits from the RigidBody2D Node. Within this class is some basic functionality encapsulated surrounding the pickup and respawn logic of items. On top of this is a Godot script template called `item_template.gd` which acts as the frontend of the Item class to allow for easily scalable code when a new item is to be implemented, since it can directly inherit from the item class. Furthermore, all items are $16 \times 16$ pixels in size.

For the multiplayer synchronization, only the position and rotation of the items are synchronized, so that across all players, the items will be at the same place. To make the synchronization more ecologically friendly, the position and rotation are only synchronized when it changes, instead of that it is synchronized every frame.

## Crate
The crate can be used to elevate players to greater heights. The crate is the most basic item in T-Stax. The crate has no additional functionality aside from the logic within the basic item class.

## Key
The key is used to open Level doors so that players can finish a level. Along with the crate, the key doesn't have any special functionality itself, since the level door checks if it collides with a key.

## Lantern
The lantern is an item which emits light. The lantern uses a 2D circular gradient to calculate how much brightness it needs to add on top of the current lighting. The lantern makes use of the PointLight2D node to achieve this easily, since a lot of the calculations are already built-in. The center of the lantern also emits some particles which resemble a flame. The particle effects are done using Godot's particle system.

## Time bomb
The time bomb is an item which explodes after a set time. The bomb will be ignited if the player touches the bomb or picks it up. When the bomb is ignited, it will emit yellow particles from the fuse to signal that the bomb is lit. If $\frac{1}{3}$ of the time has elapsed, the bomb will also emit orange particles, and after $\frac{2}{3}$ of the time it will also emit red particles. If the time has elapsed, the bomb will explode. It will call the `kill` method on all colliding bodies in its exploding radius, and it will emit exploding particles. After the exploding particles are done emitting, the bomb will respawn. The `kill` method is a method within Player, item, object, etc. that will decides what will happen when it 'dies'. So a player will respawn, and a destroyable block will get destroyed.

The syncronization of when a bomb is ignited, or when it needs to respawn it's unignited, is done via rpc calls. Doing this syncronization via rpc calls ensures that the syncronization is done effictively, and its also done once, which is hence greener.

## Trampoline
The trampoline is an item which launches a player or an item in the direction it is facing in. The trampoline uses a set `bounce_strength` and its own rotation to calculate a vector which should be the new velocity when a player or an item has a valid collision with the trampoline. For players this vector can be applied immediatly to its velocity, but for items the `apply_central_impulse()` method is used to keep the physics system in check.

To decide wether a collision with the trampoline is valid (i.e. a player or objects lands on the top-side of the trampoline) the positions of the player and the trampoline are normalized, and then the angle is calculated between them. If the angle is smaller than 60 degrees, the collision is considered valid.

Also, when a player is holding a trampoline, or a player is holding a player which holds a trampoline, the trampoline is disabled for the players which are in the holding chain. Players which are not holding said trampoline can still bounce off of it.

# Objects
In this section, all the objects within T-Stax will be discussed. All objects inhert from the StaticBody2D node and cannot be picked up by players.

## Death Spikes
Death spikes are an object which call the `kill` method of a player when it collides with its 'killzone'.

## Destroyable Block
Destroyable blocks are an object which can be destoyed if its `kill` method is called. When this method is called (This is only possible by the bomb), it will make an rpc call to call `queue_free()` on itself, freeing it from memory and destroying it.

## Level door
The level door is used to transition between levels in the game. The door object can be locked or unlocked. If the door is locked, the player must find a key to unlock the door. Once the door is unlocked, the player can enter the door to transition to the next level. The door object also keeps track of the number of players that have entered the door. Once all players have entered the door, the door will transition to the next level.

## Platform
The platform requires a certain amount of players to be on it to move. Moving is done on the host player's machine, the clients then match the host's position.


