This handles the Lobby as well as the user input to said lobby
##  NewPool
Method to create a new empty pool and make channels and maps.
<br>
The method returns said Pool.
<br>
Sample Usage:

    thisPool := newPool()

## Start
This is a method that is attached to every pool variable. Once called it will start the PoolUpdate method as a goroutine and listen on all pool channels for input. It also handles said input by saving it in its fields for further use. 
<br> 
It takes a boolean as parameter to determine whether the method will exit if the killpool boolean has been set to true. (This gets passed to the PoolUpdate Method)
<br>
It does not return a value.
<br>
Sample Usage:

    this.Pool.Start(false)

## PoolUpdate
The method is only called by Start as a coroutine and is responsible for handling reoccurring tasks for every lobby. It checks whether the lobby is empty and is able to close the lobby (if lobby not permanent). Every 200 milliseconds it also sends an update for the player positions to every connected client. 
<br>
It takes a boolean as a parameter which determines whether the lobby is permanent or not as well as the pool it is attached to.
<br>
It does not return a value.
<br>
Sample Usage:

    go PoolUpdate(pool, isPermanent)

## InitInputHandler
This method is called once a user has connected and has been successfully authenticated. It generates a client variable with the connection, the Playername and the playerID. The generated client will always have a Pool of nil as the client has not joined a room yet. 
<br>
This method then calls the HandleInput method for the client.
<br>
This method takes the client connection (as a pointer), the map with all active lobbies as well as the client username as parameters.
<br>
Sample Usage:

     InitInputHandler(socketConn, roomList, userName)

## HandleInput
Similar the Start() method, this method is attached to the all variables based on  the client interface.
<br>
This method listens for client input via the websocket and will pass it to GenerateMessage. If the clients pool is nil the next message will be handled as a join message. If no lobbyID to join was provided a new Lobby will be generated.
<br>
The parameter for this function is the map containing all lobbies.
<br>
Sample Usage:

    c.HandleInput(LobbyMap)
## GenerateMessage
This method handles user input and communicates with the lobby via channels. The method is provided with the client message as a byte array and extracts all relevant fields of the payload based on its type variable.
<br>
This method takes the payload as a byte array and the client that the payload is from as parameters.
<br>
It does not return a value (yea the name might be misleading)
<br>
Sample Usage:

    GenerateMessage(payload, client)