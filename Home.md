Welcome to the Zombi-Escape wiki!


----
# Documentation
## Prefabs
### - _Cameras_
### CameraTracking:
* Description:  
    A specialized camera that follows the target player.
* Attributes:  
    + **trackedPlayer** _[GameObject]_ player instance that will be tracked by the camera.
* Methods:  
    + **setTrackedPlayer** _(GameObject player):[void]_  Set the trackedPlayer.   
        - player : _[GameObject]_  player's gameobject to be tracked by the camera.  
        - _return_ : _[void]_
### MultiCameraManager:
* Description:  
    Controls the generation of cameras depending on the numbers of players.
* Attributes:  
    + **playerCamera_prefab** _[GameObject]_ PlayerCamera Prefab to be instantiated for each player
* Methods:  
    + **setPlayers** _(ArrayList newPlayers):[void]_  Set the list of players to whom the cameras will be generated.   
        - newPlayers : _[ArrayList<GameObject>]_  List of players' gameobjects.  
        - _return_ : _[void]_