# Events

## Client Events
##### "error"

*Fired upon a connection error.* 

##### "connect"

*Fired upon a successful connection including a successful reconnection.*

##### "disconnect"
- ```reason``` (*string*) 

*Fired upon a disconnection.*

##### "reconnect"

*Fired upon a successful reconnection.*

##### "reconnecting"
- ```attempts``` (*number*)
- ```delay``` (*number*)

*Fired upon an attempt to reconnect.*


## Socket Events

##### "error" 
- ```message``` (*any*)

*Fired when an error occurs.*

##### "{message}"
- ```name``` (*string*)
- ```message``` (*any*)
- ```need_ack``` (*bool*)
- ```ack_messages``` (*any*[])

*Fired when specified message is received.*
