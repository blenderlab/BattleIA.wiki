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

