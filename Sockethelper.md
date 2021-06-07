This creates the websocket connection and sending data to clients.
##  WsEndpoint
This method upgrades an http connection to a websocket connection. 
<br>
This method takes an http.Reponsewriter and a (pointer to) http.Request as parameters
<br>
This method returns a websocket connection and an error (if an error occured)
<br>
Sample Usage:

    var  wsConn, err = SocketHelper.WsEndpoint(httpResp, httpReq)

## Sender
This method sends a payload over a given socket connection.
<br>
The parameters for this method are the client connection (as a pointer) and a message to send (in the form of an [ReturnMessage](Server Package)).
<br>
The method returns an error or nil.
<br>
Sample Usage:

    Sender(client.Conn, message)