**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

## Document Overview
This document entails a breakdown of the major design decisions of the game with regards to each of its components. The components covered are as follows:
* Player Game Interactions
    * Main View
    * Player Controls
    * Game Settings/Options
    * Combat
    * Objectives
    * In-game UI and Menus
    * Game Time
* Internal Game Systems
    * Networking
    * Game Data
    * Combat
    * Objectives
    * Movement

## Design Overview
The final game will be a local area network based game built on Unity as per project specifications. Due to the use of Unity, a component based architecture will be used as this is how Unity is designed. This will allow reusability of the code in the form of components in the game engine which will save on costs in the form of time. The organization of the components is based on its functionality with respect to the game as a whole. Having the game designed in this way keeps the hierarchy organized and modular.

## Player Game Interactions
Player game interactions refer to all aspects of the game that the player can control to some extent. The design decisions made are done to affect a visible part of the player experience.

### Main View
* How does the camera system work?
* Is it perspective or orthogonal?
* Are there multiple cameras? Can other players on the network see through my camera?
* Does the camera follow the player? If so, how?
* Can the camera/view system be altered in any way?

The view in the game will be third person. Originally, it was designed to be orthographic and top down, but through testing, it was discovered that this view was problematic. Thus, to remedy and provide a better experience, a third person camera will be used. Each player will have a camera following their respective avatars. Cameras will only be spawned locally on the client and will not be accessible to other clients. The view will also be controlled by mouse movement as well as player character rotation and translation.

### Player Controls 
* What are the main controls?
* What can a player control/directly move?
* How is control and player movement related? How is movement implemented?
* Can the controls be changed?

Control of player movement is done through a **WASD** based movement system. The **WASD** keys control lateral movement while the mouse will control rotation. Skills will be bound to the numbers 1, 2, 3 and 4 at the top row of the keyboard. This makes the controls grouped up physically in one space on the keyboard. This also makes the controls follow a more conventional scheme like something found in the game *Smite* developed by *Hi-Rez Studios*. As such, experienced gamers will find the controls in this game to be easy to pick up. Movement in-game will also be physics driven, utilizing velocity and forces to adjust the motion and pathing of player characters. Currently, it is out of scope to implement a custom controls option to the game, however a player may use the default Unity game loader to modify inputs for the game. 

### Game Settings/Options
* What settings can the player alter/change?
* From where can players make changes?
* Are changes made by the player persistant throughout the game as well as when closing then reopening the game?
* Are there any differences between the settings from the main menu versus the in-game menu?

The developement of the game was planned to fit a 8 month time period. To fit the ambitions of the project, game settings for the player have been reduced to a very minimal state. What will be included is basic volume control, broken down into multiple parts. The player will be able to make the changes through both the main nenu and in-game menu. Resolution will be soft locked after the game is launched from the default Unity game launcher. Changes made to the game are not going to be persistent as saving game data is currently out of scope to the game as it is instance based. There will be no differences between the settings menu in the main menu versus the in-game menu except for organization for screen space.

### Combat
* What does combat entail with regards to the player?
* What can the player engage in combat with?
* How much of the game is combat part of?
* Is combat mandatory?

Combat in the game involves the player facing off against other players as well as game spawned monsters. The player will have access to a maximum of 4 skills as well as a basic attack which shoots out a projectile. Within a match, the player may choose to avoid combat, however the map will encourage players to encouter each other and the dungeon's monsters will attack players near it. In this regard, the player has options in their play style.

### Objectives
* What is the goal of the player while they are in a match?
* What can a player do during a match?
* How does the game determine if a player is the winner?
* How will the player learn about the objectives?

The top level goal of the game is to collect as many artifacts as possible. Each player will start in their own spawn area away from the artifacts. A compass around the player character will direct the player in the direction of the artifact. The player must then overcome obstacles in the form of other players and monsters to obtain the artifact and return it back to their respective starting zone. By the end of the game, the player with the highest score wins. The player will learn of this in a small *How to play* text in the main menu. 

### In-Game UI and Menus
* What will be in the game's menus?
* How will the player access the in-game menu?
* What information will be displayed by the in-game UI elements?

All menus in the game will contain options that the player may change. The main menu will have options to start or join a match. The menu while in a match will allow the player to leave the game as well as volume options. While in match, it will also notify the player what IP the game they are in is currently being hosted on. The main GUI the player will see in a match will display which skills the player has equipped, the cooldowns for each skill when used, their character's total health, and the number of artifacts they have collected. A diegetic part of the GUI will be the compass that points the player towards the artifact. The player will also be able to see a monster's health. To access the menu to leave a match, the player must press the escape key. This was done to follow the convention used in most games.

### Game Time
* What is the expected run time of a match?
* What is the general flow of a match?

A match is set to have a maximum run time of 15 minutes. If the player meets a set points requirement, the match can be shorter than 15 minutes. The replayability of the game comes from it being a player versus player game. Witin a match, there are 3 phases. The *Pre-Phase*, *Dungeon Phase* and *Score Phase*. The first phase is the prephase where the player selects their avatar and desired skills for the rest of the match. The phase that follows is the dungeon phase. The dungeon phase is the main game loop in which the players seek out and retrieve artifacts to score points. Finally, the last phase is the score phase. The score phase comes when a cap score requirement is met by a player or the time runs out. This is when the score is displayed to the players that participated in the match and a winner is declared. The time of the game is designed to be capped due to the map size being small and the need for keeping the player captivated.

## Internal Game Systems (Behind the Scenes)
This section is written with regards to everything the player cannot directly interact with or influence.
<!-- * Internal Game Systems
    * Networking
    * Game Data
    * Combat
    * Objectives
    * Game Time
    * Movement -->

### Networking
* Is a local area network the only way to connect to another player?
* Can this game be played locally without a network, ie. can it be played single player?
* How does a player get into a game with another player?
* Why implement multiplayer through a network when splitscreen or couch co-op do not come with the issues that arise with networking?

The game currently only supports peer to peer connections at the moment and only when both clients are on the same local area network. As the project is utilizing networking as an asset, pushing the game to be completely online is out of scope with the time allotted. There will also be no single player component as the game is designed to be strictly multiplayer. For a player to connect to another player, they must be on the same local area network and use the host player's IP address. The game needed a method to be played on two seperate computers as the couch co-op/splitscreen methods did not fit the vision for what the final game will be. Such an approach would reduce the competitive nature of the game, as players would be able to see what their opponents are doing at all times. Thus, we decided to incorporate networking into our game.

### Game Data
* How is the data for the game being stored?
* Is any data persistent even when the game is closed?
* How are player characters defined within the game system?
* What is used to implement the more dynamic elements of the game, such as hero types and skills?

The game will not have any persisting data after it has been built. Data that will be saved are hero definitions and skill definitions for in-game use. As such, settings that have been modified by the player while playing the game will not be saved after the game has been closed. The character defining stats, such as hero type and health, will be implemented through Unity's scriptable objects to allow for quicker content creation through a base template. 

### Combat
* How is combat handled by the game?
* What character stats are relevant to combat?
* Will attacks vary based on hero type?
* What happens when a player dies?
* How is monster AI being handled?

Combat in game will be projectile based. The basic attacks will be a projectile attack that does minimal damage. To perform damage calculations, the game will be using Unity's built-in physics engine to detect collisions to initiate the calculations. The current design of the game is planned to have 5 major stats that have an effect on combat, which are health, magical attack, magical defence, physical attack and physical defence. Most of these stats mainly correspond directly to the two types of damage in the game - magical and physical attacks. These stats are mainly altered through the choice of hero type, however, attacks and skills do not change. In addition, the hero avatar will also change according to the hero type. When a player dies in combat, they respawn after a momentary delay at their starting location. This encourages the players to take risks with their strategies. The monsters in the game are composed of two parts, navigation and decision making. For navigation, the AI will utillize Unity's navigation components such as nav meshes and nav agents. This will allow the implementation of the decision making to be much more streamlined. The monsters will generally prioritize attacking closer players until that player is dead. Monsters will also be unable to spawn in each player's respective starting area. 

### Objectives
* How are artifacts spawned? Where are they spawned?
* Does killing monsters count towards the end score?

As of the current design, artifacts are spawned at specific locations hand placed on the map. The artifacts spawn only when a point is scored by a player. Artifacts are also dropped when the player who is carrying it is killed. Monsters will not count towards the score as they are intended to be obstacles.