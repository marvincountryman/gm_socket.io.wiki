# Objects

## Client
##### Client:on(event_name, callback)
- ```event_name``` (*string*) [Event names](https://github.com/marvincountryman/gm_socket.io/wiki/Events#client-events)
- ```callback``` (*function*)

*Registers callback parameter as a listener for specified event.*


##### Client:off(event_name)
- ```event_name``` (*string*) 

*UnRegisters listener for specified event.*

##### Client:off_all()

*UnRegisters all listeners.*


##### Client:socket([namespace])
- ```namespace``` (*string*)
- **returns** (*[Socket](#socket)*)

*Returns a new [Socket](#socket) instance with specified namespace if provided.*


##### Client:connect(uri[, query, http_extra_headers])
- ```uri``` (*string*)
- ```query``` (*table*)
- ```http_extra_headers``` (*table*)

*Connects client to specified uri.  "query", and "http_extra_headers" parameters are optional, however required to be string key and string value.*

##### Client:disconnect()

*Disconnects client.*

## Socket

##### Socket:on(event_name. callback)
- ```event_name``` (*string*) [Event names](https://github.com/marvincountryman/gm_socket.io/wiki/Events#socket-events)
- ```callback``` (*function*)

*-*

##### Socket:off(event_name)
- ```event_name``` (*string*)

*-*

##### Socket:off_all()

*-*

##### Socket:emit(event_name, message, ack_handler)
- ```event_name``` (*string*)
- ```message``` (*any*)
- ```ack_handler``` (*function*)

*-*
