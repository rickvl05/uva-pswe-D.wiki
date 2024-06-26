This section will discuss all items which are present in T-Stax. An item is a phenomenon within T-Stax which is able to be picked up by the player, excluding players themselves. Objects are a phenomenon which are not able to be picked up, but have some additional logic behind them compared to regular blocks.

# Items
In this section, all the items within T-Stax will be discussed. All items inherit from a general script called `item.gd` which contains the Item class. The item class itself inherits from the RigidBody2D Node. Within this class is some basic functionality encapsulated surrounding the pickup and respawn logic of items. On top of this is a Godot script template called `item_template.gd` which acts as the frontend of the Item class to allow for easily scalable code when a new item is to be implemented, since it can directly inherit from the item class. Furthermore, all items are $16 \times 16$ pixels.

## Crate
The crate can be used to elevate players to greater heights. The crate is the most basic item in T-Stax. The crate has no additional functionality aside from the logic within the basic item class.

## Key
The key is used to open Level doors so that players can finish a level. Along with the crate, the key doesn't have any special functionality itself, since the level door checks if it collides with a key.

## Lantern
The latern is an item which emits light. The lantern uses a 2D circular gradient to calculate how much brightness it needs to add on top of the current lighting. The lantern makes use of the PointLight2D node to achieve this easily. The center of the lantern also emits some particles which resemble a flame. The particle effects are done using Godot's particle system.

## Time bomb
The time bomb is an item which explodes after a set time. The bomb will be ignited if the player touches the bomb or picks it up. When the bomb is ignited, it will emit yellow particles from the fuse to signal that the bomb is lit. If $\frac{1}{3}$ of the time has elapsed, the bomb will also emit orange particles, and after $\frac{2}{3}$ of the time it will also emit red particles. If the time has elapsed, the bomb will explode. It will call the `kill` method on all colliding bodies in its exploding radius and it will emit exploding particles. After the exploding particles are done emitting, the bomb will respawn.

## Trampoline
Boing!

# Objects
In this section, all the objects within T-Stax will be discussed.

## Death Spikes
owee!

## Destroyable Block
kabooomm!!!

## Leveldoor
yay!

## Platform
bbzzz!


