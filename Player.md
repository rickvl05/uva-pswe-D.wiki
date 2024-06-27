# Player
The player has the ability to move, jump, grab and throw and enter doors. The player capabilities are implemented using a finite state machine that tracks the current state of a player.
Player movement and states are only calculated on the client controlling the player, the position and animations are then synced to the other clients.

## Finite State Machine

## Grab / Throw
Players are able to grab and throw both items and other players. Players are also able to grab and throw when they are held by other players and they are able to grab and throw players that are already holding something.

When a player grabs an item, the player will copy the colliders of the grabbed
item and attach them to the player. This is done to ensure that the player
collides with the environment as if the player is holding the item. These
colliders are only copied on client side and are not synced to the other
clients. When the player throws the item, the colliders are removed and the
item is thrown with a certain force. The force is only applied on the host for
items and on the authorative client if it is a player. This is done to prevent
syncing issues.

Issues when throwing or grabbing while being held by another player are
resolved by updating colliders of all players under the player. This is done by
sending a message to all players in the chain to update their colliders.

Grabbing an object is done by sending a request to the host to grab the object.
The host will then check if the object is not held by another player, if the
object is not held by another player, the host will send a message to the
requesting client to grab the object. This is done to prevent race conditions
when multiple players try to grab the same object.

The tracking of held items is done in the scripts of the held items. For
rigidbody's this is only done on the host and for players this is only done on
their authorative client. This is done to prevent syncing issues.

## Player Helmet
The helmet is a staticbody on top of the player that only get detected by other
players and rigidbody's. This is done to allow horizontal movement when a
player or rigidbody is on top of the player. Without the helmet players are
stuck when another player or rigidbody is on top of the player.