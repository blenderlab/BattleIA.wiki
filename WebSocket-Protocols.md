## From Clients to Server ##

### Starting a new Bot 
 
**Used for** : sending a message to the server when the bot wants to join the game  
**Type** : Standard Websocket  
**Size** : One string  
**Description** :  
`ws://[server IP]:[serverPort]/bot`


## From Server to Viewer

### Add energy cell 

**Used for** : send a message when an energy cell is  spawned on the map  
**Type** : Buffer of bytes  
**Size** : 3 bytes  
**Description** :   
  * byte[0] : character : "E"
  * byte[1] : integer : X position
  * byte[2] : integer : Y position

## From Server to Client

### Presentation packet

**Used for** : Before starting to play, the server requests it's friendly name from the client using this packet. Afterwards, this packet serves no purpose  
**Type** : Buffer of bytes  
**Size** : 1 bytes  
**Description** :   
  * byte[0] : character : "O"

### Turn packet

**Used for** : Notifies the client of a new turn. Contains various informations about the turn, the energy, the shield level, and the clock level.
**Type** : Buffer of bytes  
**Size** : 9 bytes  
**Description** :   
  * byte[0] : character : "T"
  * byte[1] + byte[2] : UInt16: The current turn
  * byte[3] + byte[4] : UInt16: The current bot's Energy
  * byte[5] + byte[6] : UInt16: The current bot's ShieldLevel
  * byte[7] + byte[8] : UInt16: The current bot's CloakLevel

### Bot's status update

**Used for** : Notifies the client of a change of it's informations.
**Type** : Buffer of bytes  
**Size** : 7 bytes  
**Description** :   
  * byte[0] : character : "C"
  * byte[1] + byte[2] : UInt16: The current bot's Energy
  * byte[3] + byte[4] : UInt16: The current bot's ShieldLevel
  * byte[5] + byte[6] : UInt16: The current bot's CloakLevel

### Area Information & Call for action

**Used for** : When it's the current bot's turn, this packet is sent to demand actions. It also contains the scanned area
**Type** : Buffer of bytes  
**Size** : variable. Likely equal to buffer[1] squared + 1. (+1 is because of the buffer[0] a.k.a packet type)
**Description** :   
  * byte[0] : character : "I"
  * byte[1] : byte: The scanned area
  * byte[2] ... byte[2+(byte[1] * byte[1])] : byte : The map of the scanned area. TODO: Define the corresponding of each byte value.

### Dead

**Used for** : Before cutting connection, the server sends this packet to the bot to notify it's death.
**Type** : Buffer of bytes  
**Size** : 1
**Description** :   
  * byte[0] : character : "D"


 