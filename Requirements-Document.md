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
- Each requirement should have an ID, related PUC, Originator (who came up with it?), 
Description, Rationale, Fit Criterion, and Priority.
- Requirment#: FR1
  Related PUC:
  Originator:  
  Description: The game shall be able to run on any systems that can run Unity.  
  Rationale:  So the system can start to perform the user's requests.
  Fit Criterion: 
  Priority: High
- Requirment#: FR2
  Related PUC:
  Originator:  
  Description: The game shall display a menu of 4 options.
  Rationale:  So the users can request service of starting a new game, resumed the last checkpoint, changing the setting and read the tutorial.
  Fit Criterion: 
  Priority: High
- Requirment#: FR
  Related PUC: 
  Originator:  
  Description: Users shall be able to choose either side of the gameplay, attackers, and defenders.  
  Rationale:  So the users can choose between PVP or PVE gaming experience.
  Fit Criterion:
  Priority: High
- Requirment#: FR
  Related PUC:
  Originator:  
  Description: There can be at least 1, at most 3 players choosing attackers, and the character which is not chosen will be controlled by AI.
  Rationale: So it gives users more freedom in terms of the players' number limit.
  Fit Criterion: 
  Priority: Med
- Requirment#: FR
  Related PUC: 
  Originator:  
  Description: The system shall allow users(of attackers)to switch between the available character's pool.
  Rationale: So the user can have complete control of the attackers' side even if there are less than 3 players.
  Fit Criterion:
  Priority: Low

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
- Requirements relating to feel, style, and theme. Should include ID, related PUC,
Originator, Description, Rationale, Fit Criterion, and Priority.

### Appearance Requirements
|  ID  |  Type  |
|------------|----------------|
|  Description  |    |
|------------|----------------|
|  Rationale  |    |
|------------|----------------|
|  Fit Criterion  |    |
|------------|----------------|
|  Priority  |    |

### Style Requirements
- "Feel" / Theme related requirements

### Requisite Assets 
- List all required assets with rationale

#### Audio

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| Background music | 7 | We have 6 levels with unique look and feel, plus our menu/pause screen, therefore we require at least 6 distinct pieces of background audio for the levels and one for the menu. |

#### Visual (Models, Sprites, Menu icons, etc.)


## Usability and Humanity Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Ease of Use Requirements

### Personalization Requirements
- Ex. Changing video/audio settings, character customization, etc.

### Learning Requirements

### Understandability and Politeness Requirements

### Accessibility Requirements


## Performance Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Speed and Latency Requirements

### Precision or Accuracy Requirements

### Reliability and Availability Requirements

### Robustness or Fault Tolerance Requirements

### Capacity Requirements

### Scalability and Extensibility Requirements

### Longevity Requirements


## Operational and Environmental Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Release Requirements
Ex. Hardware, audio levels, lighting levels, etc.

### Expected Physical Environment


## Maintainability and Support Requirements

### Maintenance Requirements

### Supportability Requirements

### Adaptability Requirements


## Security Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Cultural Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Legal Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Compliance Requirements
- Do you need your product to comply with any licensing requirements or other
imposed requirements?

### Standards Requirements
- Do you need your product to comply with existing standards (or standards
constrained by an external party)?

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