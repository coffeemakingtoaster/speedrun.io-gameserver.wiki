## Type guide

 - 1 - join command, not necessary but use it => Server checks if client is in room and ignores code
 - 2 - new Highscore
 - 3 - new Player Position
 - 4 - chat message (not implemented yet)

## Package structure
All interfaces mentioned in this wiki entry are defined in the [Objecthelper](https://gitlab.mi.hdm-stuttgart.de/speedrun.io/speedrun.io-gameserver/-/blob/master/src/Helper/Objecthelper/ObjectStructures.go)
Packages received from clients get unpacked into an interface of the following structure: 

    type  ClientMessage  struct {
    	    Type int  `json:"type"`
    	    LobbyData LobbyData `json:"LobbyData"`
    	    Highscore int64  `json:"highscore"`
    	    PlayerPos PlayerPosition `json:"playerpos"`
    	    ChatMessage string  `json:"chat"`
        }
  When sending packages to the server it is important to use the json tags for the data. 
  The two other interfaces relevant for the client package are LobbyData and PlayerPosition:
  
LobbyData:

    type  LobbyData  struct {
    	ID string  `json:"LobbyID"`
    	MapCode string  `json:"MapID"`
    	LobbyName string  `json:"Name"`
    }
  
  PlayerPosition:

    type  PlayerPosition  struct {
    	Name string  `json:"PlayerName"`
    	PosX int  `json:"y"`
    	PosY int  `json:"x"`
    	VelX int  `json:"yVel"`
    	VelY int  `json:"xVel"`
    	IsDashing bool  `json:"isDashing"`
    }

While this is the structure used for every message, the authorization  (and therefore the very first) message:

    type  AuthMessage  struct {
    	Name string  `json:"name"`
    	Skin string  `json:"skinID"`
    }