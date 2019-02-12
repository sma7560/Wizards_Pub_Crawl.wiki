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
    * In-game UI
    * Game Time
* Internal Game Systems
    * Networking
    * Game Data
    * Combat
    * Objectives
    * Game Time

## Design Overview
The final game will be a local area network based game and will be built on Unity as per project specifications. As Unity will be used, a component based architecture will be used as it is how Unity is designed to work. This will allow the reusability of code in the form of components in the game engine which will save on costs in the form of time. The organization of the components is based on its functionality with respect to the game as a whole. Having the game designed in this way keeps the hierarchy organized and modular.

## Player Game Interactions

## Internal Game Systems