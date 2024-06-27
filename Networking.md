# High Level Networking API
For the networking in the game we used the Godot High Level Networking API. This API relies solely on UDP under the hood and internally has a server-client structure. When using the API however, it acts more as a peer to peer network, were the server is just another peer with more authorities. The API consists of three parts, all of which out game uses. These parts are further explained below.

## Mimicking connections through UDP

The Godot Networking API mimics connections through UDP. It does this through its signal system. The host first starts a server. Clients can then 'connect' to the server. Upon a successful connection, on each peer connected to the network the `peer_connected` signal is emitted. This way each peer is notified of new peers. The newly joined peer also has a `server_connected` signal emitted. This way it knows when to start communicating with the serer.

One disadvantage of using UDP for this is that trying to connect to a non-existent server only results if failure on the client's end when the attempted connection times out. This is the reason that it takes 30 seconds for the menu to unlock itself to make a new connection after trying to start an impossible connection. 

When disconnecting signals are also emitted: `peer_disconnected` or `server_disconnected` depending on who the peer was. This allows the clients to gracefully recover when the server leaves/crashes.

To avoid having to synchronize levels mid play through, new players can only join a host when they are in the lobby. While playing a game, the server will deny any and all incoming connections. Furthermore, we have limited the player count to 4. Theoretically, both Godot and our game can handle many more simultaneous players, but we found it difficult to create fun levels for more than 4 players where all players are needed to solve the puzzles.

## Multiplayer Spawners and Synchronizers

To dynamically spawn in new players we use Godot's multiplayer spawner. This spawner automatically copies all newly instantiated nodes of a certain type on the server to all clients. This spawner also ensures that the multiplayer synchronizer can sync the players correctly.

The multiplayer synchronizers can synchronize attributes of nodes across all peers. One peer can be the authority for a certain node: this is the case with the players, so that controlling your own character always feels snappy. The server is the authority for all physics items, like the crates and bombs. This means the server performs all physics calculations for all items in the scene and updates the position and rotation of the items across the entire network.

## RPC calls

For more fine grained network control Godot offers Remote Procedure Calls: functions that can be called remotely by other peers. The arguments of these RPC calls are the way to transfer custom data. RPC calls can be sent reliably or unreliably, on all peers or one specific peer, and either by just the server or by any other peer in the network. We mostly used RPC calls in our games for things that have to be sent reliably. These include synchronizing custom player attributes (like player color), changing to new levels and picking up and throwing/dropping items. We also used RPC calls for the chat feature.

# Green Coding
As the Networking API relies on UDP, we do not have the acknowledgement overhead that a TCP connection would require. The unreliability that UDP carries with it does not pose a problem for synchronizing things like player position, as a few lost or out of order packets do not affect game play in a notable way. The use of UDP thus results in fewer packets being sent over the network and therefore less energy consumed. For the information that should be sent reliably (e.g. level changes or pick-up notifications) Godot provides the aforementioned `reliable` option for RPC calls. For these calls the API mimics TCP's acknowledgement system for that specific RPC call.