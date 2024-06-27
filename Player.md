# Player
The player has the ability to move, jump, grab and throw and enter doors. The player capabilities are implemented using a finite state machine that tracks the current state of a player. Every state has its own capabilities (e.g. you can move in the move state but not in the held state) while some capabilities are shared. To improve the gameplay feel coyote time and a jump buffer have been implemented. Coyote time is a short timer after leaving a platform in which you are still allowed to jump, this ensures that you still jump if you press the jump button slightly too late. The jump buffer is a short timer before landing in which jump presses are still registered as jumping, this ensures that you still jump if you press the jump button too early. Player movement and states are only calculated on the client controlling the player, the position and animations are then synced to the other clients.

## Finite State Machine
The finite state machine is used to manage the states of the player. The current state is updated whenever the physics, input, or frame functions pass a new state to the state machine. The state machine then calls the exit function of the current state and the enter function of the new state. Then the state machine will call the process functions of the new state until a new state is returned.

We chose to use a state machine to manage the player states because it is easily expandable, allows for easy debugging, and is easy to understand. It is also easy to add state specific behaviour while also allowing for behaviour shared between states.

### Spawn State
The starting state of the player. In this state players do not have control over their movement and are falling.

The animation assigned to the spawn state is the egg falling animation which is
shared between all players as the color of the players is not yet determined
when a player is instantiated. At the time of the egg breaking animation this
is known and the player specific animation is played.

State Flow:

	Spawn -> Idle - When the egg breaking animation is finished and the player is on the floor.
	Spawn -> Held - When the egg breaking animation is finished and the player is grabbed.
from the sky.

### Idle State
Players are in this state when they are not moving and not in the air. From this state, the player can grab or throw items/players and interact with doors.

State Flow:

	Idle -> Jump - When the player presses the jump button.
	Idle -> Walk - When the player presses the left or right arrow keys.
	Idle -> Fall - When the player is no longer on the floor.
	Idle -> Held - When the player is grabbed.

### Walk State
Players are in this state when they are moving horizontally on the ground. From this state, the player
can move, grab or throw items/players and interact with doors.

State Flow:
	Walk -> Idle - When the player stops moving.
	Walk -> Jump - When the player presses the jump button.
	Walk -> Fall - When the player falls off the ground.
	Walk -> Held - When the player is grabbed.

### Jump State
Players are in this state when they just pressed the jump button. From this state, the player can grab or throw items/players and interact with doors.

State Flow:

	Jump -> Idle - When the player is not moving and is on the ground.
	Jump -> Walk - When the player is moving left or right and is on the ground.
	Jump -> Fall - When the player is falling in the air.
	Jump -> Held - When the player is grabbed.

### Fall State
Players are in this state when they are falling through the air. From this state, the player can grab or throw items/players and interact with doors. Players can also move in this state.

State Flow:

	Fall -> Idle - When the player lands on the ground without moving horizontally.
	Fall -> Walk - When the player lands on the ground and moves horizontally.
	Fall -> Jump - When the player presses the jump button and has coyote time left.
	Fall -> Held - When the player is grabbed.

### Held State
Players are in this state when they are held by another player. From this state, the player grab or throw items/players. The player can not move but they can flip their direction.

State Flow:

	Held -> Fall - When thrown by the player holding them.

### Death State
Players are in this state when they are killed.

State Flow:

	Death -> Spawn - When the player dies, they enter the death state. After
			 the death animation is finished, the player respawns and
			 enters the spawn state.


## Grab / Throw
Players are able to grab and throw both items and other players. Players are also able to grab and throw when they are held by other players and they are able to grab and throw players that are already holding something.

When a player grabs an item, the player will copy the colliders of the grabbed item and attach them to the player. This is done to ensure that the player collides with the environment as if the player is holding the item. These colliders are only copied on client side and are not synced to the other clients. When the player throws the item, the colliders are removed and the item is thrown with a certain force. The force is only applied on the host for items and on the authorative client if it is a player. This is done to prevent syncing issues.

Issues when throwing or grabbing while being held by another player are resolved by updating colliders of all players under the player. This is done by sending a message to all players in the chain to update their colliders.

Grabbing an object is done by sending a request to the host to grab the object. The host will then check if the object is not held by another player, if the object is not held by another player, the host will send a message to the requesting client to grab the object. This is done to prevent race conditions when multiple players try to grab the same object.

The tracking of held items is done in the scripts of the held items. For rigidbody's this is only done on the host and for players this is only done on their authorative client. This is done to prevent syncing issues.

## Player Helmet
The helmet is a staticbody on top of the player that only get detected by other players and rigidbody's. This is done to allow horizontal movement when a player or rigidbody is on top of the player. Without the helmet players are stuck when another player or rigidbody is on top of the player.