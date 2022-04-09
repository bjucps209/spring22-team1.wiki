# Overview

The level builder will allow the user to place the enemy, neutral, and player cities wherever they want on the map, and decide on the season in which they want to play. It will then save and load the level in the main program so that the user can play the game using the level they created.  

# File Format 


## File Format
* File will be in binary.
* File will begin with the string "Level" to prove that it is a proper save file of the game.
* File will then have an integer X representing the number of items in the Entity List.
* Following that, there will be X sections representing X entities.
  * Section will start with a string identifying the season
  * Section will then have two doubles representing the location coordinates.
  * There will be a char representing nationality.

## Sample File
*(Text representation of binary)*
```
Level
4
Spring|5|21|P|
Summer|100.0|100.0|P|
Fall|70.4|46.2|N|
Winter|300.2|267.4|E|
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
