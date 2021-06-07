This validates users (not implemented yet) based on their jws token.
##  ValidateUser
This method validates a user based on his JWS token. 
<br>
The method takes the token as a string as parameter.
<br>
The method returns a bool based on the token and its legitimacy.
<br>
Sample usage:

    if ValidateUser(userToken){
    	//do stuff
    }