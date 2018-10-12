# Requirements Document (Rev 0)

**Prepared by:** Natural 1 Games

Team Member 1 - Ethan Chan

Team Member 2 - Simon Ma

Team Member 3 - Susan Yuen

Team Member 4 - Thien Trandinh

Team Member 5 - Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 07-10-2018

<!-- 1. PROJECT DRIVERS -->

## The Purpose of the Project

### Background

Total Party Kill is developed to provide entertainment to the general public in a multiplayer setting, granting different experiences to its players all within one game. The purpose of the project is to develop an entertaining and re-playable game that encourages teamwork and competition, and to ultimately market the product to the public.

### Goals

* **Player's goal:** the goals of the players are to experience both a competitive and co-operative game, depending on what role the player chooses. The goal of the player is also to experience an intensive and engaging real-time strategy or dungeon crawling game, and to ultimately be entertained while bonding with their friends through gaming.
* **Developer's goal:** the goals of the developers are to gain experience in game development, and to set the foundation for the future direction of Natural 1 Games.

## Stakeholders

#### The Client
* **Dr. Jacques Carette**: A professor in the Computing and Software department at McMaster University. He is the overseer of the game's development and the head of the course SFWR ENG 4GP6B, for which the game is being developed for. He also sets requirements of the project which must be fulfilled.
* **Sasha Soraine**: The teaching assistant of the SFWR ENG 4GP6B course, whom marks and provides feedback for each milestone of the project, set by Dr. Carette.
#### The Customers
The customers of the game are members of the general public aged 13+ whom are interested in dungeon crawler or real-time strategy games, and are looking for a multiplayer game with these elements to play with their friends. Customers of the game also may be looking for a competitive or co-op experience, and have friends whom share these interests.
#### Other Stakeholders
Other stakeholders of the project include **Natural 1 Games**, as this project will serve as game development experience for its developers. It will be the first project developed by the studio, and will act as an important foundation for the studio's future outlook.

## Mandated Constraints

### Solution Constraints

The development of the game must be done on the Unity game engine, as imposed by Dr. Jacques Carette. Therefore, the project will be developed on the Unity game engine to fulfill this constraint.

### Implementation Environment of the Current System

* The game must be implemented on an device running an operating system which supports the Unity game engine.
* The input devices will be constrained to a keyboard and mouse or track-pad, as these are the available input devices currently on the PC market.

### Partner or Collaborative Applications

* Constraints imposed by the Unity game engine must be met, as the developers will be using this game engine to develop the game itself. Therefore, limitations of the game engine will also translate to limitations on the game's content.
* Constraints imposed by the Windows OS must be met, as this will be the operating system used by the game's developers.
* Constraints imposed by assets used for the game must be met. The graphics of the game will be limited to the asset resources available to the project.

### Off-the-Shelf Software

The product will be developed with Unity (ver. 2018.2.10f1). It is required that the specified version is used to develop the game in order to avoid any compatibility problems between different versions. Therefore, a device running Unity (ver. 2018.2.10f1) is required to develop the game. Players of the game are required to have a device running Windows OS, as well as a keyboard, mouse or other pointing device, and monitor in order to interact with the game's interface and perform actions.

### Schedule Constraints

A playable version of the game with a minimum of 15 minutes of play time must be completed by April 2019, as imposed by the Dr. Carette. However, full development to market does not have an applicable schedule constraint.

### Budget Constraints

The budget constraint for the development of the game is $200 for possible purchases of assets, as this is the maximum budget that Natural 1 Games is willing to supply. All software used to develop the game is free, and the hardware required to develop and play the game are already owned by the project members.

## Naming Conventions and Terminology

* **PC**: Personal computer. A device that runs an operating system which can interact with programs, and serves as a personal use computer to an individual.
* **RTS**: Real-time strategy. A sub-genre of strategy gaming in which the game-play runs on real-time. This genre typically involves the player controlling units and other strategical pieces on a map in order to achieve an objective.
* **Attacker**: A playable character in the dungeon-crawling aspect of the game whom is exploring the dungeon and attempting to achieve objectives laid out for them by the game.
* **Defender**: The player of the RTS side of the game, whom controls strategical pieces on the dungeon map to stop attackers from reaching their objectives.

## Relevant Facts and Assumptions

### Relevant Facts

* The Unity game engine is free to use for those who are not an incorporated business or company, and will have a Unity logo visible at startup of the game.
* Unity has an asset store with assets that can be used in the development of a Unity game by its purchaser, both commercially and personally.

### Assumptions

* No member outside of the Natural 1 Games team will sell or resell the product or any part of the product for commercial value.
* Original graphics are not required for the making of the product, and that third-party assets are acceptable for use, with appropriate credit and under proper use of its license.

<!-- 2. PRODUCT SCOPE -->

## The Scope of the Work

### Existing Inspirations
- Games that inspired this one.

### Context of the Work
- Motivating factors to keep in mind during development 
- What is expected of you, this game, etc.?


## The Scope of the Product

### Product Boundary
- Project boundaries identify what should be included in the project as well as what should not be included. 

### Product Use Case (PUC) Table
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
| | | | |

### Individual Product Use Cases
- Give each use case number, name, trigger condition, preconditions, procedure, and outcome.

<!-- 3. FUNCTIONAL REQUIREMENTS -->

## Functional Requirements
 Each requirement should have an ID, related PUC, Originator (who came up with it?), 
Description, Rationale, Fit Criterion, and Priority.

|  ID: FR1 |  Type  |
|------------|-------------------------------------------|
|  PUC:  |Originator: Zihao Chen(Oct 12, 2018)  |
|  Description  |  The game shall be able to run on all systems which can run Unity.  |
|  Rationale  |  So our multiplatform game can provide convenience for users  |
|  Fit Criterion  | Users start up the game and the process begins to initialize.   |
|  Priority  |  Very High    |
|Satisfaction |Dissatisfaction|

|  ID: FR2 |  Type  |
|------------|-------------------------------------------|
|  PUC:  |Originator: Zihao Chen(Oct 12, 2018)  |
|  Description  |  The game shall be able to run on all systems which can run Unity.  |
|  Rationale  |  So our multiplatform game can provide convenience for users  |
|  Fit Criterion  | Users start up the game and the process begins to initialize.   |
|  Priority  |  Very High    |
|Satisfaction |Dissatisfaction|
### Appearance Requirements


### Core Mechanics
- Functional reqs related to the core mechanics of your game

#### Primary Gameplay Mode
- FRs related to the main game mode
- Don't forget game progression/win conditions/etc (link to high-concept if possible)

#### Alternate Game Modes
- FRs related to alternate game modes if applicable

### Menus and other Systems
- FRs related to other system interactions (ex. "Clicking the play button on the menu starts the game")

<!-- 4. NON-FUNCTIONAL REQUIREMENTS -->

## Look and Feel Requirements
### Appearance Requirements
|  ID  4.1|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game model should be high-fantasy-like, while looking real and plausible  |
|  Rationale  |  The game should look like a high-fantasy setting, while looking like it could actually exist  |
|  Fit Criterion  |  Users relate the graphics to Lord of the Rings game  |
|  Priority  |  Medium  |

### Style Requirements
|  ID  4.2|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game should have an adventurous exploration feel  |
|  Rationale  |  The game should provide excitement through the suspense of exploration  |
|  Fit Criterion  |  The map will have both rewards, and punishment deciding on what the player does  |
|  Priority  |  Very high  |

|  ID  4.3|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The characters should be undefined  |
|  Rationale  |  Players should be allow to "create" and customize their characters to fit their own style of playing.|
|  Fit Criterion  |  After creation, players will have created a "unique" character that suits their style |
|  Priority  |  High  |

|  ID  4.3|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The user interface in-match should be simple, and not screen-space intensive  |
|  Rationale  |  The game should provide just enough UI to let the player know how to play, and not distract them  |
|  Fit Criterion  |  The game will use generic-based icons/buttons that have obvious usage, as well as making sure it's just big enough to be easily usable  |
|  Priority  |  High  |

### Requisite Assets 
- List all required assets with rationale

#### Audio

|  ID  4.4|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |    |
|  Rationale  |    |
|  Fit Criterion  |    |
|  Priority  |    |
|  Number Required  |    |

#### Visual (Models, Sprites, Menu icons, etc.)

|  ID  4.5|  Type  Non-Functional|
|------------|----------------|
|  Description  |    |
|  PUC  | Originator |
|  Rationale  |    |
|  Fit Criterion  |    |
|  Priority  |    |

## Usability and Humanity Requirements

### Ease of Use Requirements

|  ID  4.6|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The user interface in-match should be quick and easy to use  |
|  Rationale  |  In a real time competitive game, players should be able to quickly execute any required actions easily  |
|  Fit Criterion  |  Most controls available to both attacker and defender will have a use-depth of 1, or 2 at most. This way the player will not have to perform more than 1 (or 2) actions to execute an action in game  |
|  Priority  |  High  |

### Personalization Requirements
- Ex. Changing video/audio settings, character customization, etc.

|  ID  4.7|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  Attackers will be able to customize their character to suit their style of playing  |
|  Rationale  |  The attackers should be made to feel like they are actually "exploring" themselves, so their created character should represent a persona of them self  |
|  Fit Criterion  |  Attacking characters will be able to choose different skills before the game starts, as well as customize it further as the game progresses.  |
|  Priority  |  Very High  |

|  ID  4.8|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  Defenders will be able to customize their character to suit their style of playing  |
|  Rationale  |  The defenders should be made to feel like they are the "evil final boss" themselves, so their created character should represent of a persona of them self  |
|  Fit Criterion  |  Defending player will be able to draft a deck that will change how the defender plays  |
|  Priority  |  Very High  |

|  ID  4.9|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The player will be able to change video and audio settings  |
|  Rationale  |  Players should be able to customize the game to their preference  |
|  Fit Criterion  |  The menu setting before match starts will allow players to change video and audio settings  |
|  Priority  |  Medium  |

|  ID  4.10|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The system will be able to change video and audio settings  |
|  Rationale  |  If a player changes settings, it can be assumed the player would want the same settings the next time they play the game  |
|  Fit Criterion  |  The game will save a default start-up setting state  |
|  Priority  |  High  |

### Learning Requirements

|  ID  4.11|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game should be attractive to more competitive gamers  |
|  Rationale  |  In order to have a fun game where players compete against each other, it should be expected that players are willing to learn and improve to win  |
|  Fit Criterion  |  Players will find the game more interesting, the more they learn on how to play the game well  |
|  Priority  |  Very high  |

### Understandability and Politeness Requirements

|  ID  4.12|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game and all its mechanics will be understandable by user, through natural intuition or in-game tutorials/hints  |
|  Rationale  |  Users should not have to rely on external sources to play the game properly  |
|  Fit Criterion  |  Users will be able to play the game without an external source of information  |
|  Priority  |  High  |

### Accessibility Requirements
|  ID  4.13|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  | The game will be accessible through any desktop OS   |
|  Rationale  |  It can be reasonably assumed that this would target a good portion of gamers |
|  Fit Criterion  |  The will be distributed through a desktop game distributor (like Steam)  |
|  Priority  |  Medium  |

## Performance Requirements

### Speed and Latency Requirements

|  ID  4.14|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will update in real time the actions of all players  |
|  Rationale  |  To make sure the game is fair, all players must always see the same current state of the game  |
|  Fit Criterion  |  All players will see the same current state of the game, although not necessarily the same view of it  |
|  Priority  |  Very High  |

|  ID  4.1|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game model should be high-fantasy-like, while looking real and plausible  |
|  Rationale  |  The game should look like a high-fantasy setting, while looking like it could actually exist  |
|  Fit Criterion  |  Users relate the graphics to Lord of the Rings game  |
|  Priority  |  Medium  |

### Style Requirements
|  ID  4.2|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game should have an adventurous exploration feel  |
|  Rationale  |  The game should provide excitement through the suspense of exploration  |
|  Fit Criterion  |  The map will have both rewards, and punishment deciding on what the player does  |
|  Priority  |  Very high  |

|  ID  4.3|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The characters should be undefined  |
|  Rationale  |  Players should be allow to "create" and customize their characters to fit their own style of playing.|
|  Fit Criterion  |  After creation, players will have created a "unique" character that suits their style |
|  Priority  |  High  |

|  ID  4.3|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The user interface in-match should be simple, and not screen-space intensive  |
|  Rationale  |  The game should provide just enough UI to let the player know how to play, and not distract them  |
|  Fit Criterion  |  The game will use generic-based icons/buttons that have obvious usage, as well as making sure it's just big enough to be easily usable  |
|  Priority  |  High  |

### Requisite Assets 
- List all required assets with rationale

#### Audio

|  ID  4.4|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |    |
|  Rationale  |    |
|  Fit Criterion  |    |
|  Priority  |    |
|  Number Required  |    |

#### Visual (Models, Sprites, Menu icons, etc.)

|  ID  4.5|  Type  Non-Functional|
|------------|----------------|
|  Description  |    |
|  PUC  | Originator |
|  Rationale  |    |
|  Fit Criterion  |    |
|  Priority  |    |

## Usability and Humanity Requirements

### Ease of Use Requirements

|  ID  4.6|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The user interface in-match should be quick and easy to use  |
|  Rationale  |  In a real time competitive game, players should be able to quickly execute any required actions easily  |
|  Fit Criterion  |  Most controls available to both attacker and defender will have a use-depth of 1, or 2 at most. This way the player will not have to perform more than 1 (or 2) actions to execute an action in game  |
|  Priority  |  High  |

### Personalization Requirements
- Ex. Changing video/audio settings, character customization, etc.

|  ID  4.7|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  Attackers will be able to customize their character to suit their style of playing  |
|  Rationale  |  The attackers should be made to feel like they are actually "exploring" themselves, so their created character should represent a persona of them self  |
|  Fit Criterion  |  Attacking characters will be able to choose different skills before the game starts, as well as customize it further as the game progresses.  |
|  Priority  |  Very High  |

|  ID  4.8|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  Defenders will be able to customize their character to suit their style of playing  |
|  Rationale  |  The defenders should be made to feel like they are the "evil final boss" themselves, so their created character should represent of a persona of them self  |
|  Fit Criterion  |  Defending player will be able to draft a deck that will change how the defender plays  |
|  Priority  |  Very High  |

|  ID  4.9|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The player will be able to change video and audio settings  |
|  Rationale  |  Players should be able to customize the game to their preference  |
|  Fit Criterion  |  The menu setting before match starts will allow players to change video and audio settings  |
|  Priority  |  Medium  |

|  ID  4.10|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The system will be able to change video and audio settings  |
|  Rationale  |  If a player changes settings, it can be assumed the player would want the same settings the next time they play the game  |
|  Fit Criterion  |  The game will save a default start-up setting state  |
|  Priority  |  High  |

### Learning Requirements

|  ID  4.11|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game should be attractive to more competitive gamers  |
|  Rationale  |  In order to have a fun game where players compete against each other, it should be expected that players are willing to learn and improve to win  |
|  Fit Criterion  |  Players will find the game more interesting, the more they learn on how to play the game well  |
|  Priority  |  Very high  |

### Understandability and Politeness Requirements

|  ID  4.12|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game and all its mechanics will be understandable by user, through natural intuition or in-game tutorials/hints  |
|  Rationale  |  Users should not have to rely on external sources to play the game properly  |
|  Fit Criterion  |  Users will be able to play the game without an external source of information  |
|  Priority  |  High  |

### Accessibility Requirements
|  ID  4.13|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  | The game will be accessible through most modern desktop, running windows (windows 7 and up) or linux   |
|  Rationale  |  It can be reasonably assumed that this would target a good portion of gamers |
|  Fit Criterion  |  A windows or linux desktop user will be able to launch and play this game |
|  Priority  |  Medium  |

## Performance Requirements

### Speed and Latency Requirements

|  ID  4.15|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  Actions performed by player must execute within the game world in real time instantly  |
|  Rationale  |  To be a real time adventure games, actions in the real world must directly translate to in-game  |
|  Fit Criterion  |  Actions of characters in game is based directly on the player's input  |
|  Priority  |  Very High  |

|  ID  4.1|6  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The current view of each player should be rendered within a quarter of a second  |
|  Rationale  |  To avoid latency/discrepancies between what players see, the view that each player sees should be rendered quickly |
|  Fit Criterion  |  When a player's view changed, the new view is immediately available  |
|  Priority  |  Very high  |

|  ID  4.17|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  Defeated enemies / consumed resources on map will be removed after 10 seconds  |
|  Rationale  |  The game should clear out unnecessary assets to both not clog up the user's screen, as well as free in-game resources   |
|  Fit Criterion  |  If a monster is defeated, or an item is consumed, it is removed from the playing field  |
|  Priority  |  Medium  |

### Precision or Accuracy Requirements

|  ID  4.18|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  inputs performed by user that correspond to an in-game action should accurately and consistently be translated to some in-game action  |
|  Rationale  |  In order to make the game feel smooth and fair, players should be able to accurately perform actions, and expect an expected outcome  |
|  Fit Criterion  |  A player that holds 'W' for 2 seconds will always move the same distance in-game assuming no in-game stat modifier is applied  |
|  Priority  |  Very High  |

### Reliability and Availability Requirements

This game does not have any reliability or availability requirements.

### Robustness or Fault Tolerance Requirements

This game does not have any robustness or fault tolerance requirements

### Capacity Requirements

|  ID  4.19|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The system should be able to handle 3 attacker characters, the floor they're currently on, as well as enemies or traps that number up to 30 are present  |
|  Rationale  |  The system should be expected to handle the greatest possible of character/npc/item spawns   |
|  Fit Criterion  |  The game currently has 3 characters, and 30 different rendered things in the current map without showing noticeable signs of game latency or performance issues. |
|  Priority  |  High  |

### Scalability and Extensibility Requirements

|  ID  4.20|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game should logically allow for upgrades and new features in the future  |
|  Rationale  |  This game is expected to get further upgrades in future outside of current scope  |
|  Fit Criterion  |  The game will be worked on afterwards, outside of current scope  |
|  Priority  |    |

### Longevity Requirements

|  ID  4.21|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  A match of the game must have a play time of at least fifteen minutes  |
|  Rationale  |  The final product must be playable for fifteen minutes for the graded demo  |
|  Fit Criterion  |  The player will be able to set up their characters(skills or decks), then potentially play through 3 floors, and potentially the final boss (Assuming attackers don't die and lose prematurely).   |
|  Priority  |  Very high  |

## Operational and Environmental Requirements

### Release Requirements
Ex. Hardware, audio levels, lighting levels, etc.

|  ID  4.22|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will run on Windows (windows 7 and up) or Linux desktops with a graphic card of GTX 550 (or equivalent) or higher |
|  Rationale  |    |
|  Fit Criterion  |    |
|  Priority  |  High  |


|  ID  4.23|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The user must have a monitor supporting 1280 minimum resolution |
|  Rationale  |  1280 minimum resolution will support majority of users  |
|  Fit Criterion  |  A person with a 1920 resolution will be able to easily launch and play the game  |
|  Priority  |  High|

|  ID  4.24|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The user must have some form of audio device for the full experience |
|  Rationale  |  Audio and music from the game is important to the gameplay experience  |
|  Fit Criterion  |  A person with speakers or headphones will be able to hear sounds from the game  |
|  Priority  |    |

### Expected Physical Environment
|  ID  4.25|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  | The user will be sitting at a computer in an indoor environment  |
|  Rationale  |  It can reasonably be assumed that players will be playing from an indoor environment on a desktop or laptop  |
|  Fit Criterion  |  A person will sit at a desktop at home to play this game  |
|  Priority  |  Medium  |

## Maintainability and Support Requirements

### Maintenance Requirements

This game does not have any maintenance requirements for the scope of the graded project.

### Supportability Requirements

This game does not contain any supportability requirements outside of tutorials or tips in-game.

### Adaptability Requirements

This game does not have any adaptability requirements. It only needs to run on its expected platform of Windows (windows 7 and up) and Linux.


## Security Requirements

|  ID  4.26|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will not allow players to modify any in-game data, attributes, or properties that they were not meant to  |
|  Rationale  |  Cheating should be prohibited in a competitive based game  |
|  Fit Criterion  |  An experienced player seeing an expected item/enemy/action should know what the result of it will be  |
|  Priority  |  Very high  |

## Cultural Requirements

|  ID  4.27|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The product will not purposefully be offensive to any religious or ethnic group  |
|  Rationale  |  Being offensive to any racial or religious groups will potentially limit the player base, as well as cause issues with publishing  |
|  Fit Criterion  |    |
|  Priority  |    |

## Legal Requirements

### Compliance Requirements

|  ID  4.28|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will follow all terms and conditions set by Unity  |
|  Rationale  |  Unity terms and conditions must be followed  |
|  Fit Criterion  |  Unity terms and conditions will be followed  |
|  Priority  |  Very high  |

|  ID  4.29|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will follow all terms and conditions set out by the course and McMaster University's academic integrity regulations  |
|  Rationale  |  Course and school's regulation must be followed  |
|  Fit Criterion  |  The rules and regulations will be followed  |
|  Priority  |    |

|  ID  4.30|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will follow all terms and conditions of the Creative Commons License  |
|  Rationale  |  The game must follow the rules and regulations of Creative Commons License  |
|  Fit Criterion  |  The rules and regulations will be followed  |
|  Priority  |  Very high  |

### Standards Requirements

|  ID  4.31|  Type  Non-Functional|
|------------|----------------|
|  PUC  | Originator |
|  Description  |  The game will follow standards set by Professor Carette  |
|  Rationale  |  Professor Carette has expected standards for the finished product  |
|  Fit Criterion  |  The game will follow standards set by Professor Carette  |
|  Priority  |  Very high  |


<!-- 5. PROJECT ISSUES -->

## Project Schedule
- Break project down into a list of tasks and schedule them appropriately


## Risks
- Identify any risks to the success of your project or its quality


## Costs
- Identify any costs (money/time) necessary for you to complete your project


## User Documentation and Training

### User Documentation Requirements

### Training Requirements


## Waiting Room
- Things you would like to implement if there is time


## Ideas for Solutions