This page describes the various screens that make up our game, screens are a distinct scene or section of the game that has its own implementation requirements. Unlike the smaller parts that make up a screen, only one screen can be active at a time.

# Splash Screen
This is the starting screen for the game. It will show for a brief amount of time, fading in to reveal the team logo, and fading out again after a few seconds to transition the game to the Main Menu screen. This screen can be skipped via a designated skip input button.

# Main Menu
The main menu is the first properly intractable screen of the game, its purpose is to allow the player to navigate to other screens. The main menu will contain some art as the background and will have buttons labeled "Play", "Settings", "About", and "Exit" which will each transition the active screen to the respective option.

# Gameplay
This is the main screen of the game, the player will spend the majority of their time on this screen. This screen contains the player, generated level including environments, enemies, hazards, items and more. The player will navigate around this screen by controlling and moving the player to manipulate the camera. The Gameplay screen also contains the HUD which displays various useful and contextual information to the player while they play.

# Pause
This screen is similar to the main menu in that its purpose is to allow the player to navigate to other screens. The pause screen leaves the state of the gameplay screen alive but not active so that it can returned too later. The pause screen allows the player to "Resume", to "Restart" or to "Exit to Main Menu" which transitions the games active screen to the respective option. Note that any option other than "Resume" should destroy the still alive gameplay screens state.

# Settings
This screen allows the player to customize various technical and non-technical aspects of the game such as resolution and texture sizes, control mappings for controller / keyboard, music and sound volumes.

# End Screen
This screen shows when either the player has failed (died) or has completed the final fight and emerged victorious. This screen shows the player various information about their play session such as enemies defeated, maximum combo achieved, time taken and an overall letter grading indicating how well they did.

# State Transition Diagram
Below is a state transition diagram that depicts how the user can move between screens.

![](https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/wiki-images/Non-Unity%20Files/screen-state-transition-diagram.png)