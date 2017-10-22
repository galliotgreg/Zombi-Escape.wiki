Welcome to the Zombi-Escape wiki!


----
# Documentation
## Prefabs
### MultiCamera:
* Description:  
    Controls the generation of cameras depending on the numbers of players.
* Attributes:  
    + **playerCamera_prefab** _[GameObject]_ PlayerCamera Prefab to be instantiated for each player
* Methods:  
    + **setPlayers** _(ArrayList newPlayers):[void]_  Set the list of players to whom the cameras will be generated.   
        - newPlayers : _[ArrayList<GameObject>]_  List of players' gameobjects.  
        - _return_ : _[void]_