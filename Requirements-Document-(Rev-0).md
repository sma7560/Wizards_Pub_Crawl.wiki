**Prepared by:** Natural 1 Games

**Team Members:** 1) Ethan Chan, 2) Simon Ma, 3) Susan Yuen, 4) Thien Trandinh, 5) Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 1. PROJECT DRIVERS @SusanSuY -->

## The Purpose of the Project

### Background

Total Party Kill is developed to provide entertainment to the general public in a multiplayer setting, granting different experiences to its players all within one game. The purpose of the project is to develop an entertaining and re-playable game that encourages teamwork and competition, and to ultimately market the product to the public.

### Goals

#### Developer's Goal
The goals of the developers are to gain experience in game development, and to set the foundation for the future direction of Natural 1 Games. Additional goals also include to showcase the technical and creative expertise of the developers.

#### Player's Goal
The goals of the players are to experience both a competitive and co-operative game, depending on what role the player chooses. The goal of the player is also to experience an intensive and engaging real-time strategy or dungeon crawling game, and to ultimately be entertained while bonding with their friends through gaming.

## Stakeholders

#### The Client
* **Dr. Jacques Carette**: A professor in the Computing and Software department at McMaster University. He is the overseer of the game's development and the head of the course SFWR ENG 4GP6B, for which the game is being developed for. He establishes requirements and milestones of the project which must be fulfilled by the developers.
* **Sasha Soraine**: The teaching assistant of the SFWR ENG 4GP6B course, whom marks and provides feedback for each milestone of the project, set by Dr. Carette.

#### The Customers
The customers of the game are members of the general public aged 13+ whom are interested in dungeon crawler or real-time strategy games, and are looking for a multiplayer game encompassing these elements to play with their friends. Customers of the game also may be looking for a competitive and/or co-op experience, and have friends whom share these interests.

#### Other Stakeholders
Other stakeholders of the project include **Natural 1 Games**, as this project will serve as game development experience for its developers. It will be the first project developed by the studio, and will act as important foundation for the studio's future outlook.

## Mandated Constraints

### Solution Constraints

The development of the game must be done on the Unity game engine, as imposed by Dr. Jacques Carette. Therefore, the project will be developed on the Unity game engine to fulfill this constraint.

### Implementation Environment of the Current System

* **Computer system**: the game must be implemented on an computerized device running an operating system which supports the Unity game engine (ver. 2018.2.10f1).
* **Input devices**: the input devices will be constrained to a keyboard and mouse or track-pad, as these are the available input devices currently on the PC market.
* **Output devices**: the output device will be constrained to a computer monitor, as this is the only available output device for a computer currently on the PC market.

### Partner or Collaborative Applications

* **Unity**: constraints imposed by the Unity game engine must be met, as the developers will be using this game engine to develop the game itself. Therefore, limitations of the game engine will also translate to limitations on the game's content.
* **Operating system**: constraints imposed by the Windows or Linux OS must be met, as they will be the operating system used by the game's developers. Limitations of the operating system will translate to limitations on the game's course of development.
* **Assets**: constraints imposed by assets used for the game must be met. The graphics of the game will be limited to the asset resources available to the project.

### Off-the-Shelf Software

The product will be developed with Unity (ver. 2018.2.10f1). It is required that the specified version is used to develop the game in order to avoid any compatibility problems between different versions.

### Schedule Constraints

A playable version of the game with a minimum of 15 minutes of play time must be completed by April 2019, as imposed by Dr. Carette in order to pass the course. However, full development to market does not have an applicable schedule constraint.

### Budget Constraints

The budget constraint for the development of the game is $200 for possible purchases of assets, as this is the maximum budget that Natural 1 Games is willing to supply. All software used to develop the game is free, and the hardware required to develop and play the game are already owned by the project members.

## Naming Conventions and Terminology

* **PC**: Personal computer. A device that runs an operating system which can interact with programs, and serves as a personal use computer to an individual.
* **OS**: Operating system. Software that supports basic functionality of a computer, such as scheduling tasks, executing applications, and controlling hardware.
* **UI**: User interface. The communication layer that allows the player to interact with the game and its mechanics using input devices.
* **PUC**: Product use case. Lists an action or event between the player and the game, and describes the event by defining its trigger, preconditions, procedure, and outcome.
* **RTS**: Real-time strategy. A sub-genre of strategy gaming in which the game-play runs in real-time. This genre typically involves the player controlling units and other strategical pieces on a map in order to achieve an objective.
* **Attacker**: A playable character in the dungeon-crawling aspect of the game whom is exploring the dungeon and attempting to achieve objectives laid out for them by the game.
* **Defender**: The player of the RTS side of the game, whom controls strategical pieces on the dungeon map to stop attackers from reaching their objectives.
* **NPC**: Non-playable character. A character present in the game that cannot be controlled by a player, and its actions and interactions with the players are set in the game's mechanics.

## Relevant Facts and Assumptions

### Relevant Facts

* The Unity game engine is free to use for those who are not an incorporated business or company, and will have a Unity logo visible at startup of the game.
* Unity has an asset store with assets that can be used in the development of a Unity game by its purchaser, both commercially and personally.
* There are sources online for audio which are free to use under the Creative Commons license.

### Assumptions

* No member outside of the Natural 1 Games team will sell or resell the product or any part of the product for commercial value.
* Original graphics and audio are not required for the making of the product. Third-party assets are acceptable for use, with appropriate credit and under proper use of its license.
* Players of the game will run the game on the intended system with the intended input and output devices. The intended system is a device running Windows 7 and up or Linux, the intended input devices are a keyboard and mouse or other pointing device which controls the cursor, and the intended output device is a computer monitor attached to the intended device running the game.

<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 2. PRODUCT SCOPE @lawlbit -->

## The Scope of the Work

### Existing Inspirations
* *Trine*, a side scrolling puzzle game in which 3 characters must work together to progress.
* *Gauntlet (1985)*, one of the first dungeon crawlers where the player chooses one of 4 heroes to go through a dungeon with friends/other players.
* *Clash Royale*, a mobile player versus player deck building game where the cards in the player's deck determines what can be done.
* *Heroes of Hammerwatch*, a rogue-lite action-adventure game in which a party of players progress through a procedurally generated dungeon.

### Context of the Work
* This game is developed for Dr.Jacques Carette and all associated teaching assistants.
* There will be at least 15 minutes worth of game-play for review and grading.
* Though the game is being created for a capstone project, the goal is to make it polished enough to bring to market.
* The target audience for the game are gamers that are ageed 13 and up and have a preference to indie, co-op, player versus player, strategy and role playing games. 

## The Scope of the Product

### Product Boundary
- TODO: Project boundaries identify what should be included in the project as well as what should not be included. 

### Product Use Case (PUC) Table
TODO:

| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
|  1  | ?        | Player   | ?            |
|  2  | ?        | Player   | ?            |

### Individual Product Use Cases
- TODO: Give each use case number, name, trigger condition, preconditions, procedure, and outcome.

|   PUC No. 1   | Event: ?           |
|---------------|:-------------------|
| Trigger       | ?                  |
| Preconditions | ?                  |
| Procedure     | ?                  |
| Outcome       | ?                  |

|   PUC No. 2   | Event: ?           |
|---------------|:-------------------|
| Trigger       | ?                  |
| Preconditions | ?                  |
| Procedure     | ?                  |
| Outcome       | ?                  |

<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 3. FUNCTIONAL REQUIREMENTS (Zihao) -->

## Functional Requirements
- TODO: Each requirement should have an ID, related PUC, Originator (who came up with it?), 
Description, Rationale, Fit Criterion, and Priority.

| ID: FR-1        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to run on all platforms which can run Unity. |
| Rationale       | Our multi-platform game can provide convenience for users.        |
| Fit Criterion   | Users start up the game and the process begins to initialize.     |
| Priority        | Very High                                                         |

| ID: FR-2        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to display menus with 4 options, New game, Resume, Settings, Quit. |
| Rationale       | So the user can easily navigate through the system       |
| Fit Criterion   | After the game initialization, a menu is displayed and providing 4 options for system to dertemine what user request to perform.     |
| Priority        | High                                                         |

| ID: FR-3        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The character in game shall perform 2D movement from top-down camera including: Up, Down, Left, Right.  |
| Rationale       | So the user can move the character which is esentials for the game        |
| Fit Criterion   | Attackers could request the movement anytime during the game, defenders can only do it during the final stage.     |
| Priority        | High                                                         |

| ID: FR-4        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The attackers shall be able to switch between available hero pools when the users of attacker side is less than 3. |
| Rationale       | So the players gain more control of Gameplay even with incomplete players number        |
| Fit Criterion   | Attackers could request the hero switch anytime during the game, defenders could not.     |
| Priority        | Medium                                                         |

| ID: FR-5        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The players shall be able to interact with other objects during the game. |
| Rationale       | So the user can access the other elements of game to get complete gameplay.        |
| Fit Criterion   | Users could interact with other objects anytime during the gameplay when the objects is available     |
| Priority        |High                                                         |

| ID: FR-6        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The game shall be able to display a game map for players. |
| Rationale       | So the user can navigate in the game world.        |
| Fit Criterion   | Users should be able to request this service anytime during the gameplay     |
| Priority        | High                                                         |

| ID: FR-7        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The system shall be able to give the location of player in game map |
| Rationale       | So the user know where they are in the game world.        |
| Fit Criterion   | The system will put player's location on the map, and the map will display it     |
| Priority        | High                                                         |

| ID: FR-8        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The system shall be able to spawn minions which attack the attackers. |
| Rationale       | So the players can respond to the minions by attacking or running away       |
| Fit Criterion   | The system will automatically spawn minion according to pre-scripted quantity and attributes     |
| Priority        | High                                                         |

| ID: FR-9        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The minions shall be able to follow players and attack. |
| Rationale       | So it makes the gameplay more challenging.        |
| Fit Criterion   | The system shall know player's real time location and some minions will only attack after triggering action     |
| Priority        | High                                                         |

| ID: FR-10        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The players shall be able to open the door to access different area. |
| Rationale       | The player will access different room or next stage so the gameplay can proceed        |
| Fit Criterion   | The state of the doors or rooms will be changed by users' request     |
| Priority        | High                                                         |

| ID: FR-11        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                               |
| Description     | The system shall analyze the attributes of attackers and defenders during the fight. |
| Rationale       | So the gameplay styles have larger varieties.       |
| Fit Criterion   | The damage and resillience will be different according to attributes     |
| Priority        | High                                                         |

| ID: FR-12        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The system shall be able to display player's attribute table|
| Rationale       | So the players can analyze and create individual gameplay style accordingly.       |
| Fit Criterion   | Users can access their attribute table anytime during the gameplay.     |
| Priority        | High                                                         |

| ID: FR-13        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The system shall be able to display player's inventory table |
| Rationale       | Players will gain new objects during the gameplay, it gives them awareness of their inventory        |
| Fit Criterion   | Users can access their inventory table anytime during the gameplay.     |
| Priority        | High                                                         |

| ID: FR-14        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The system shall be able to display the attribute table of inventories. |
| Rationale       | So the players can analyze their inventories       |
| Fit Criterion   | Users can access the attribute table of their inventories anytime during the gameplay     |
| Priority        | Medium                                                         |

| ID: FR-15        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The passive effect of inventories shall take place as soon as players use it. |
| Rationale       | So the player will have fluent game experience.        |
| Fit Criterion   | Users open the inventory table and click use of the item and the effect happens immediately. |
| Priority        | Medium                                                         |

| ID: FR-16        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The players shall be able to view their objectives list.|
| Rationale       | So the player can make plan for the next step of gameplay      |
| Fit Criterion   | Users can access their objectives list anytime during the gameplay.     |
| Priority        | High                                                         |

| ID: FR-17        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The players shall be able to view their in-game currency. |
| Rationale       | So the players can determine how to invest in the gameplay       |
| Fit Criterion   | The in-game currency should be viewable via HUD throughout the gameplay    |
| Priority        | High                                                         |

| ID: FR-18        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The attackers shall be able to view their current attacker cards slot. |
| Rationale       | So the player can be more aware of the situation and make plan for the gameplay         |
| Fit Criterion   | The card slot should be viewable via HUD throughout the gameplay at a size of 8   |
| Priority        | High                                                         |

| ID: FR-19        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The defenders shall be able to view their current defenders cards slot. |
| Rationale       | So the player can be more aware of the situation and make plan for the gameplay        |
| Fit Criterion   | The card slot should be viewable via HUD throughout the gameplay     |
| Priority        | High                                                         |

| ID: FR-20        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description     | The system shall be able to control the unused attackers' characters when the attackers players is less than 3 |
| Rationale       | So our game provide more tolerence in terms of the players' number limit       |
| Fit Criterion   | Attackers could request the hero switch anytime during the game, the defenders could not.     |
| Priority        | High                                                         |

| ID: FR-21        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to display the health of the players. |
| Rationale       | So the user can be more aware of the gameplay situation       |
| Fit Criterion   | Players can view their HP via HUD all the time during the gameplay.    |
| Priority        | High                                                         |

| ID: FR-22        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to display the cool down time of the players' skills. |
| Rationale       | So the user can analyze and make plan for the gameplay      |
| Fit Criterion   | Players can view their skills' cool down time via HUD all the time during the gameplay.   |
| Priority        | High                                                         |

| ID: FR-23        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to display the health of the players' allies. |
| Rationale       |  So the user can be more aware of the gameplay situation       |
| Fit Criterion   | Players can view their allies' health through a gauge above allies' head     |
| Priority        | High                                                         |

| ID: FR-24        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The NPC in game shall be able to interact with players |
| Rationale       | So the gameplay can proceed       |
| Fit Criterion   | After the player interact with NPC, it shall provides a catalogue for players to choose options from     |
| Priority        | High                                                         |

| ID: FR-25        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The catalogue of NPC shall proceed the gameplay |
| Rationale       | The effect or change of state should take place as soon as the player choose options in the catalogue     |
| Fit Criterion   | Players approach NPC and manually trigger the catalouge and the catalouge will take effect when players choose an option     |
| Priority        | High                                                         |

| ID: FR-26        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to display menus with 4 options, New game, Resume, Settings, Quit. |
| Rationale       | So the user can easily navigate through the system       |
| Fit Criterion   | After the game initialization, it provides 4 options for user to dertemine what user request to perform.     |
| Priority        | High                                                         |

| ID: FR-27        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall be able to display an energy bar of the players |
| Rationale       |  So the user can be more aware of the gameplay situation        |
| Fit Criterion   |Players can view their current energy number via HUD all the time throughout the gameplay.   |
| Priority        | High                                                         |

| ID: FR-28        | Type: Functional                                                  |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall determine if players have enough energy to use a card|
| Rationale       |  So the user can use card according to game rules        |
| Fit Criterion   |Players can consume their energy and use card if the energy is sufficient.   |
| Priority        | High                                                         |












### Core Mechanics
- TODO: Functional reqs related to the core mechanics of your game

#### Primary Gameplay Mode

| ID: FR-GP1        | Type: Functional (Menu)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
| Description| The system shall determine attackers lose when they run out of all six lives from their shared lifepool |
| Rationale       | So the gameplay can end        |
| Fit Criterion   | Players lose life when their health reaches 0. Attackers lose when their life pool is empty     |
| Priority        | High                                                         |

| ID: FR-GP2        | Type: Functional (Gameplay)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator:                              |
|Description| The system shall determine attackers lose when they run out of time before they reach the next state of the game|
| Rationale       | So the gameplay can end        |
| Fit Criterion   | Attackers have to reach the endpoint of current level and proceed to next phase     |
| Priority        | High                                                         |

#### Alternate Game Modes
 TODO: FRs related to alternate game modes if applicable

### Menus and other Systems
| ID: FR-m1        | Type: Functional (Menu)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall load a new game as soon as the player hit the New game button. |
| Rationale       | So the gameplay can begin.|
| Fit Criterion   | After the game started, a menu is displayed and providing 5 options for system to dertemine what user request to perform.     |
| Priority        | Very High                                                         |

| ID: FR-m2        | Type: Functional (Menu)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall load the previous state of a saved game as soon as the player hit the Resume button. |
| Rationale       | So the players can resume the gameplay        |
| Fit Criterion   | After the game started, a menu is displayed and providing resume options for users to choose     |
| Priority        | Medium                                                         |

| ID: FR-m3        | Type: Functional (Menu)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall display the current system configuration as soon as the player hit the Setting button. |
| Rationale       | So the player can customized the gameplay       |
| Fit Criterion   | After the game started, a menu is displayed and providing Setting options for users to choose      |
| Priority        | High                                                         |

| ID: FR-m4        | Type: Functional (Menu)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall allow users to change the configuration of the system |
| Rationale       | So the player can customized the gameplay      |
| Fit Criterion   | After players click setting, players can change the configuration in the setting menu     |
| Priority        | High                                                         |

| ID: FR-m5        | Type: Functional (Menu)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall display a simple tutorials as soon as the player hit the Help button |
| Rationale       | So it increase the ease of use of the system     |
| Fit Criterion   | After players click Help, players can see the text message which imforms the control of the gameplay     |
| Priority        | High                                                         |

| ID: FR-m6        | Type: Functional (Menu)                                                 |
|:----------------|:------------------------------------------------------------------|
| PUC: ?          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Description     | The system shall terminate as soon as the player hit the Quit button |
| Rationale       | So it increase the ease of use of the system and protect the integrity of saved files    |
| Fit Criterion   | After players click Quit, the game will exit itself safely   |
| Priority        | High                                                         |

<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 4. NON-FUNCTIONAL REQUIREMENTS @Chaozs -->

## Look and Feel Requirements

### Appearance Requirements
| ID: NFR-1     | Type: Non-Functional (Look and Feel - Appearance)                                             |
|:--------------|:----------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                     |
| Description   | The game model should adopt a realistic high-fantasy world.                                   |
| Rationale     | The game should appear to be high fantasy, but still look like it could realistically exist.  |
| Fit Criterion | Users relate the graphics to the "Lord of the Rings" game.                                    |
| Priority      | Medium                                                                                        |

### Style Requirements
| ID: NFR-2     | Type: Non-Functional (Look and Feel - Style)                                         |
|:--------------|:-------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                            |
| Description   | The game should have an adventurous exploration feel.                                |
| Rationale     | The game should provide excitement through the suspense of exploration.              |
| Fit Criterion | The game will provide both rewards and punishment depending on the player's actions. |
| Priority      | High                                                                                 |

| ID: NFR-3     | Type: Non-Functional (Look and Feel - Style)                                                      |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The playable characters should not be pre-defined.                                                |
| Rationale     | Players should be allowed to "create" and customize their characters to fit their own play-style. |
| Fit Criterion | After creation, players will have created a "unique" character that suits their style.            |
| Priority      | High                                                                                              |

| ID: NFR-4     | Type: Non-Functional (Look and Feel - Style)                                                      |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The in-game UI should be simple and not screen-space intensive.                                   |
| Rationale     | The game should provide just enough UI to let the player know how to play, and not distract them. |
| Fit Criterion | The game will use generic icons/buttons with affordance, and ensure that the size is just large enough to be easily visible and used. |
| Priority      | High                                                                                              |

### Requisite Assets 
- TODO: List all required assets with rationale

#### Audio

| ID: NFR-5     | Type: Non-Functional (Requisite Assets - Audio) |
|:--------------|:------------------------------------------------|
| PUC: ?        | Originator: ?                                   |
| Description   | ?                                               |
| Rationale     | ?                                               |
| Fit Criterion | ?                                               |
| Priority      | ?                                               |

#### Visual (Models, Sprites, Menu icons, etc.)

| ID: NFR-6     | Type: Non-Functional (Requisite Assets - Visual) |
|:--------------|:-------------------------------------------------|
| PUC: ?        | Originator: ?                                    |
| Description   | ?                                                |
| Rationale     | ?                                                |
| Fit Criterion | ?                                                |
| Priority      | ?                                                |

## Usability and Humanity Requirements

### Ease of Use Requirements

| ID: NFR-7     | Type: Non-Functional (Usability and Humanity - Ease of Use)                                       |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The in-game UI should be quick and easy to use.                                                   |
| Rationale     | In a real-time competitive game, players should be able to quickly execute any desired actions easily. |
| Fit Criterion | Most controls available to both attacker and defender will have a use-depth of 1 or 2 at most. This way, the player will not have to perform more than 1 or 2 actions to execute an in-game action. |
| Priority      | High                                                                                              |

### Personalization Requirements

| ID: NFR-8     | Type: Non-Functional (Usability and Humanity - Personalization)                                   |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | Attackers will be able to customize their character to suit their style of playing.               |
| Rationale     | The attackers should be made to feel like they them-self are the ones exploring, therefore created character should represent a persona of them-self. |
| Fit Criterion | Attacking characters will be able to choose different skills before the game starts, as well as customize it further as the game progresses. |
| Priority      | High                                                                                              |

| ID: NFR-9     | Type: Non-Functional (Usability and Humanity - Personalization)                                   |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The defender will be able to customize their character to suit their play-style.                  |
| Rationale     | The defender should be made to feel like they are the "evil final boss", so their created character should represent that respective persona of them-self. |
| Fit Criterion | The defending player will be able to draft a deck that will change how the defender plays.        |
| Priority      | High                                                                                              |

| ID: NFR-10    | Type: Non-Functional (Usability and Humanity - Personalization)            |
|:--------------|:---------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                  |
| Description   | The player will be able to change video and audio settings.                |
| Rationale     | Players should be able to customize the game settings to their preference. |
| Fit Criterion | The menu settings will allow players to change video and audio settings.   |
| Priority      | Medium                                                                     |

| ID: NFR-11    | Type: Non-Functional (Usability and Humanity - Personalization)                             |
|:--------------|:--------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                   |
| Description   | The system will be able to change video and audio settings.                                 |
| Rationale     | If a player changes the settings, it can be assumed the player would want the same settings the next time they play the game. |
| Fit Criterion | The game will save a default start-up setting state.                                        |
| Priority      | High                                                                                        |

### Learning Requirements

| ID: NFR-12    | Type: Non-Functional (Usability and Humanity - Learning)                                         |
|:--------------|:-------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                        |
| Description   | The game should be attractive to competitive gamers.                                             |
| Rationale     | In order to have a fun game where players compete against each other, it should be expected that players are willing to learn and improve to win. |
| Fit Criterion | Players will find the game more interesting the more they learn about the game's mechanics.      |
| Priority      | Very High                                                                                        |

### Understandability and Politeness Requirements

| ID: NFR-13    | Type: Non-Functional (Usability and Humanity - Understandability and Politeness)                 |
|:--------------|:-------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                        |
| Description   | The game and all its mechanics will be understandable through natural intuition or in-game tutorials/hints. |
| Rationale     | Users should not have to rely on external sources to play the game properly.                     |
| Fit Criterion | Users will be able to play the game without an external source of information.                   |
| Priority      | High                                                                                             |

### Accessibility Requirements
| ID: NFR-14    | Type: Non-Functional (Usability and Humanity - Accessibility)                                   |
|:--------------|:------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                       |
| Description   | The game will be accessible through any PC.                                                     |
| Rationale     | It can be reasonably assumed that a majority of the target audience will play the game on a PC. |
| Fit Criterion | The game will be distributed through a PC game distributor (like Steam).                        |
| Priority      | Medium                                                                                          |

## Performance Requirements

### Speed and Latency Requirements

| ID: NFR-15    | Type: Non-Functional (Performance - Speed and Latency)                                                 |
|:--------------|:-------------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                              |
| Description   | The game will update in real-time corresponding to the actions of all players.                         |
| Rationale     | To ensure the game is fair, all players must always see the same current state of the game.            |
| Fit Criterion | All players will see the same current state of the game, although not necessarily the same view of it. |
| Priority      | Very High                                                                                              |

| ID: NFR-16    | Type: Non-Functional (Performance - Speed and Latency)                                            |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | Actions performed by players must execute within the game world in real-time instantly.           |
| Rationale     | To be a real-time adventure game, actions in the real world must directly translate to in-game.   |
| Fit Criterion | Actions of characters in-game is based directly on the player's input.                            |
| Priority      | Very High                                                                                         |

| ID: NFR-17    | Type: Non-Functional (Performance - Speed and Latency)                             |
|:--------------|:-----------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                          |
| Description   | The current view of each player should be rendered within a quarter of a second.   |
| Rationale     | To avoid latency/discrepancies between what players see, the view that each player sees should be rendered quickly. |
| Fit Criterion | When a player's view is changed, the new view is immediately available.            |
| Priority      | Very High                                                                          |

| ID: NFR-18    | Type: Non-Functional (Performance - Speed and Latency)                                   |
|:--------------|:-----------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                |
| Description   | Defeated enemies and consumed resources on the map will be removed after 10 seconds.     |
| Rationale     | The game should clear out unnecessary assets to avoid clutter on the players' screen, as well as free in-game resources. |
| Fit Criterion | If a monster is defeated or an item is consumed, it is removed from the playing field.   |
| Priority      | Medium                                                                                   |

### Precision or Accuracy Requirements

| ID: NFR-19    | Type: Non-Functional (Performance - Precision or Accuracy)                               |
|:--------------|:-----------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                |
| Description   | Inputs performed by the user that correspond to an in-game action should accurately and consistently be translated to some in-game action. |
| Rationale     | In order to make the game feel smooth and fair, players should be able to accurately perform actions and witness the expected outcome. |
| Fit Criterion | A player that holds 'W' for 2 seconds will always move the same distance in-game assuming no in-game stat modifier is applied. |
| Priority      | Very High                                                                                |

### Reliability and Availability Requirements

The game does not have any reliability or availability requirements.

### Robustness or Fault Tolerance Requirements

The game does not have any robustness or fault tolerance requirements.

### Capacity Requirements

| ID: NFR-20    | Type: Non-Functional (Performance - Capacity)                                                       |
|:--------------|:----------------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                           |
| Description   | The system should be able to handle 3 attacker characters, the current floor, and a total number of 30 enemies and traps. |
| Rationale     | The system should be expected to handle the greatest possible number of character, NPC, or item spawns.  |
| Fit Criterion | The game renders 3 characters and 30 different objects in the current map without showing noticeable signs of game latency or performance issues. |
| Priority      | High                                                                                                |

### Scalability and Extensibility Requirements

| ID: NFR-21    | Type: Non-Functional (Performance - Scalability and Extensibility)                        |
|:--------------|:------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                 |
| Description   | The game should logically allow for upgrades and new features in the future.              |
| Rationale     | The game is expected to get further upgrades in the future outside of the current scope.  |
| Fit Criterion | The game will be worked on afterwards, outside of the current scope.                      |
| Priority      | High                                                                                      |

### Longevity Requirements

| ID: NFR-22    | Type: Non-Functional (Performance - Longevity)                                    |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | A match of the game must have a play-time of at least fifteen minutes.            |
| Rationale     | The final product must be playable for fifteen minutes for the graded demo.       |
| Fit Criterion | The player will be able to set up their characters or deck, potentially play through 3 floors, and potentially the final boss (assuming attackers don't die and lose prematurely). |
| Priority      | Very High                                                                         |

## Operational and Environmental Requirements

### Release Requirements
<!-- Ex. Hardware, audio levels, lighting levels, etc. -->

| ID: NFR-23    | Type: Non-Functional (Operational - Release)                                      |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The game will run on Windows 7 and up, or Linux desktops with a graphic card of GTX 550 (or equivalent) or higher. |
| Rationale     | ?                                                                                 |
| Fit Criterion | ?                                                                                 |
| Priority      | High                                                                              |

| ID: NFR-24    | Type: Non-Functional (Operational - Release)                                         |
|:--------------|:-------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                            |
| Description   | The user must have a monitor supporting 1280*720 minimum resolution.                 |
| Rationale     | 1280*720 minimum resolution will support the majority of users.                      |
| Fit Criterion | A person with a 1280*720 resolution will be able to easily launch and play the game. |
| Priority      | High                                                                                 |

| ID: NFR-25    | Type: Non-Functional (Operational - Release)                                      |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The user must have some form of audio device for the full experience.             |
| Rationale     | Audio and music is an important aspect of the game-play experience.               |
| Fit Criterion | A person with speakers or headphones will be able to hear sounds from the game.   |
| Priority      | Medium                                                                            |

### Expected Physical Environment
| ID: NFR-26    | Type: Non-Functional (Environmental - Physical Environment)                                   |
|:--------------|:----------------------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                                     |
| Description   | The user will be sitting at a computer in an indoor environment.                              |
| Rationale     | It can reasonably be assumed that players will be playing from an indoor environment on a PC. |
| Fit Criterion | The player will sit at a desktop at home to play this game.                                   |
| Priority      | Low                                                                                           |

## Maintainability and Support Requirements

### Maintenance Requirements

The game does not have any maintenance requirements for the scope of the graded project.

### Supportability Requirements

The game does not contain any supportability requirements outside of tutorials or tips in-game.

### Adaptability Requirements

The game does not have any adaptability requirements. It only needs to run on its expected platform of Windows (Windows 7 and up) and Linux.

## Security Requirements

| ID: NFR-27    | Type: Non-Functional (Security)                                                   |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The game will not allow players to modify any in-game data, attributes, or properties that are not intended to be tampered with. |
| Rationale     | Cheating should be prohibited in a competitive based game.                        |
| Fit Criterion | An experienced player seeing an expected item, enemy, or action should know what the result of it will be. |
| Priority      | Very High                                                                         |

## Cultural Requirements

| ID: NFR-28    | Type: Non-Functional (Cultural)                                                   |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The product will not purposefully be offensive to any religious or ethnic group.  |
| Rationale     | Being offensive to any racial or religious groups will potentially limit the player base, as well as cause issues with publishing. |
| Fit Criterion | ?                                                                                 |
| Priority      | Very High                                                                         |

## Legal Requirements

### Compliance Requirements

| ID: NFR-29    | Type: Non-Functional (Legal - Compliance)                   |
|:--------------|:------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                   |
| Description   | The game will follow all terms and conditions set by Unity. |
| Rationale     | Unity terms and conditions must be followed.                |
| Fit Criterion | Unity terms and conditions will be followed.                |
| Priority      | Very High                                                   |

| ID: NFR-30    | Type: Non-Functional (Legal - Compliance)            |
|:--------------|:-----------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)            |
| Description   | The game will follow all terms and conditions set out by the course and McMaster University's academic integrity regulations. |
| Rationale     | The course and school's regulation must be followed. |
| Fit Criterion | The rules and regulations will be followed.          |
| Priority      | Very High                                            |

| ID: NFR-31    | Type: Non-Functional (Legal - Compliance)                                       |
|:--------------|:--------------------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                                       |
| Description   | The game will follow all terms and conditions of the Creative Commons License.  |
| Rationale     | The game must follow the rules and regulations of Creative Commons License.     |
| Fit Criterion | The rules and regulations will be followed.                                     |
| Priority      | Very High                                                                       |

### Standards Requirements

| ID: NFR-32    | Type: Non-Functional (Legal - Standards)                           |
|:--------------|:-------------------------------------------------------------------|
| PUC: ?        | Originator: Thien Trandinh (Oct 12, 2018)                          |
| Description   | The game will follow standards set by Professor Carette.           |
| Rationale     | Professor Carette has expected standards for the finished product. |
| Fit Criterion | The game will follow standards set by Professor Carette.           |
| Priority      | Very High                                                          |

<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 5. PROJECT ISSUES @sma7560 -->

## Project Schedule
- TODO: Break project down into a list of tasks and schedule them appropriately

## Risks
- TODO: Identify any risks to the success of your project or its quality

## Costs
- TODO: Identify any costs (money/time) necessary for you to complete your project

## User Documentation and Training

### User Documentation Requirements
TODO

### Training Requirements
TODO

## Waiting Room
- TODO: Things you would like to implement if there is time

## Ideas for Solutions
TODO