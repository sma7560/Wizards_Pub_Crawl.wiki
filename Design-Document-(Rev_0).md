# Design Decisions Document

**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

## Document Overview
On this page is a breakdown of the major design decisions of the game with regards to each of its components. The components covered are as follows:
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
    * Game Time
    * Movement

## Design Overview
The final game will be a local area network based game and will be built on Unity as per project specifications. As Unity will be used, a component based architecture will be used as it is how Unity is designed to work. This will allow the reusability of code in the form of components in the game engine which will save on costs in the form of time. The organization of the components is based on its functionality with respect to the game as a whole. Having the game designed in this way keeps the hierarchy organized and modular.

***

## Player Game Interactions
Player game interactions refer to all aspects of the game that the player can control to some extent. The design decisions made are done to affect a visible part of the player experience.

### Main View
* How does the camera system work?
* Is it perspective or orthogonal?
* Are there multiple cameras? Will other players on the network be able to see through my camera?
* Does the camera follow the player? If so, how?
* Can the camera/view system be altered in any way?

The view in the game will be third person. Originally it was designed to be orthographic and top down but through testing it was discovered this view would be problematic. Thus to remedy and provide a better experience a third person camera will be used. Each player will have a camera following their respective avatars. Cameras will only be spawned locally on the client and will not be able to be accessed by other clients. The view will also be controlled by mouse movement as well as player character rotation and translation. 

### Player Controls 
* What are the main controls?
* What can a player control/directly move?
* Can the controls be changed?

The will be implementing a WASD based movement system. The WASD keys control lateral movement and the mouse will control rotation. Skills will be bound to the numbers 1, 2, 3 and 4 at the top row of the keyboard. This makes the controls grouped up physically in one space on the keyboard. This also makes the controls follow a more conventional scheme like something found in the game *Smite* developed by *Hi-Rez Studios*. This makes the game easier to pickup and learn for new players. Currently it is out of scope to implement a custom controls option to the game however a player may use the default Unity game loader to modify inputs for the game. 

### Game Settings/Options
***

## Internal Game Systems