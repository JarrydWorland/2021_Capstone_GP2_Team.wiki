The environment of our game is built out of various hand-crafted modular rooms which are randomly placed together to create random levels, with the exception of the main hub. This section will describe some of those rooms and the static objects within them that make up our intractable environments.

# Rooms

Most rooms will contain a selection of doors, as well as some hand-placed enemies, enemy-spawners and environmental hazards. If particular enemies are wanted to create a particular kind of engagement (such as placing a ranged enemy in the corner of the room surrounded by a moat) they can be placed directly, however often the room just wants to have some enemies spawn at particular locations and for that enemy-spawners can be used, which will select a random enemy to spawn. If a room contained enemies, defeating all the enemies will cause the room to spawn some loot, the rarity of which is based on the players combo which they have accumulated.

# Tutorial Scene

![tutorial room 1](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/new-wiki-content/assets/Tutorial_1.PNG)

When the player begins the game for the first time, they will be put into the opening tutorial Scene. This room looks more or less like the other rooms in the game, except the controls will be clearly displayed on the ground they are standing on (moving and shooting to start with).

![tutorial room 2](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/new-wiki-content/assets/Tutorial_2.PNG)

The door will open and the player will enter a room with a single lamp enemy that fires very slowly compared to other lamps and cannot kill the player (but it can still damage them until their health reaches 1). When this enemy is defeated the doors will not open as usual. Instead, a tutorial item will drop to help the player practice picking up and using items. The player will not be able to get into the hub room without using this item first.

# "Hub" Scene

![hub room concept image](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/new-wiki-content/assets/Hub%20Room.PNG)

The main hub area contains a door that leads to the main game scene, as well as another locked door, which will automatically be unlocked after the player has collected three keys in the main game. Upon reaching this room, the game will be considered finished. Conclusion text and imagery will be displayed to emphasize this.

The hub world will contain at least 3 screens which keycards can interact with. When all three keycards have been used, the door to the left will open and then the player can go through it, triggering the ending.

# Environmental Hazards

Environmental hazards are objects that can appear within rooms that are part of the environment, these objects are capable of damaging or otherwise negatively effecting the player. 

# Hazards

| Environmental Hazard | Description |
| ---                  | ---         |
| Spikes         |Damages entities if they walk across.|
| Water Puddle          |Increases Speed of Entities that walk across it.|

# Potential Hazards

The following hazards we would like to implement, but do not necessarily make sense given the change in setting.

| Environmental Hazard | Description |
| ---                  | ---         |
| Broken Glass         | Damages entities if they walk across, Slows Entities while on the glass. |
| Acid Spill           | Damages Entities if they walk across this, slows Entities, causes damage after entities off the acid spill like the poison(old) status from Pokemon. Melt Status.|
| Flame Throwers       | Causes Damage to Entities, gives Melts status. |
| Oil Spill            | Increases Speed of Entities |
| Electrified Puddle | Damages entities if they walk across |
| Hole in the Floor | Kills Entities that fall through |
| Broken Speaker | Stuns Entities that go near it for a brief period of time |
| Falling Disco Ball | Damages Entities if in landing zone |