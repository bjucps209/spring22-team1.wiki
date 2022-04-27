# Overview

The level builder will allow the user to place the enemy, neutral, and player cities wherever they want on the map, decide on which kind of troops to use, and decide on the season in which they want to play. It will then save and load the level in the main program so that the user can play the game using the level they created.  

# File Format 


## File Format
* File will be in binary.
* Begins with the string "Civilization209" to prove that it is a proper save file of the game.
* Int for score
* Char identifying the season 
* Char for level type
* Int X representing the number of items in the Entity List.
* Following that, there will be X sections representing X entities.
  * two doubles representing the location coordinates.
  * Int Turn count 
  * Int Population
  * Char representing nationality.
  * Boolean selected 
  * Char city type

## Sample File
*(Text representation of binary)*
```
Civilization 209
300
S
4
5|21|0|0|P|false|S|
100.0|100.0|0|0|P|false|F|
70.4|46.2|0|0|N|false|S
300.2|267.4|0|0|E|false|S
```

# Links 
[Level Designer Model](https://github.com/bjucps209/spring22-team1/tree/main/Civ209%20LVLBuilder/src/model)  
[Level Data Class](https://github.com/bjucps209/spring22-team1/blob/main/Civ209%20LVLBuilder/src/LevelData.java)  
[Level Data Tests](https://github.com/bjucps209/spring22-team1/blob/main/Civ209%20LVLBuilder/src/LevelDataTests.java)

# Design Review 
* Date: 4/8/22  
* Time: 6:20 p.m.  
* Reviewer: Rhys Fuller   
* Suggestions: Rework save so it takes the cities locations and the map season.  
* Revisions: Completed
