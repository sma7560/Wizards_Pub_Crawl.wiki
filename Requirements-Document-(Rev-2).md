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
The goals of the players are to experience both a competitive and cooperative game, depending on what role the player chooses. The goal of the player is also to experience an intensive and engaging real-time strategy or dungeon crawling game, and to ultimately be entertained while bonding with their friends through gaming.

## Stakeholders

#### The Client
* **Dr. Jacques Carette**: A professor in the Computing and Software department at McMaster University. He is the overseer of the game's development and the head of the course SFWR ENG 4GP6B, for which the game is being developed for. He establishes requirements and milestones of the project which must be fulfilled by the developers.
* **Sasha Soraine**: The teaching assistant of the SFWR ENG 4GP6B course, whom marks and provides feedback for each milestone of the project, set by Dr. Carette.

#### The Customers
The customers of the game are members of the general public aged 13+ whom are interested in dungeon crawler or real-time strategy games, and are looking for a multiplayer game encompassing these elements to play with their friends. Customers of the game also may be looking for a competitive and/or co-op experience, and have friends whom share these interests.

#### Other Stakeholders
* **Natural 1**: This project will serve as game development experience for its developers. It will be the first project developed by the studio, and will act as important foundation for the studio's future outlook. The outcome of this project will also impact the grades of the developers, as well as possible future career opportunities depending upon final judgement from judges whom are members of the game industry.
* **Judges**: This project will also be judged by members of the game industry upon the project's final deadline. The judges will play a part in the grading of the final product.

## Mandated Constraints

### Solution Constraints

The development of the game must be done on the Unity game engine, as imposed by Dr. Jacques Carette. Therefore, the project will be developed on the Unity game engine to fulfill this constraint.

### Implementation Environment of the Current System

* **Computer system**: the game must be implemented on an computerized device running an operating system which supports the Unity game engine (ver. 2018.2.10f1).
* **Input devices**: the input devices will be constrained to a keyboard and mouse or trackpad, as these are the available input devices currently on the PC market.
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
* **RTS**: Real-time strategy. A sub-genre of strategy gaming in which the gameplay runs in real-time. This genre typically involves the player controlling units and other strategical pieces on a map in order to achieve an objective.
* **Attacker**: The side playing the dungeon-crawling aspect of the game whom is exploring the dungeon and attempting to achieve objectives laid out for them by the game.
* **Defender**: The player of the RTS side of the game, whom controls strategical pieces on the dungeon map to stop attackers from reaching their objectives.
* **Hero**: An attacker character in the game that is controllable and customizable through appearance and skills by players on the attacking, dungeon-crawling side.
* **NPC**: Non-playable character. A character present in the game that cannot be controlled by a player, and its actions and interactions with the players are set in the game's mechanics.
* **AI**: Artificial intelligence. Refers to computer controlled actions of entities in the game, programmed by the developers.
* **HP**: Health points. The points allocated to heroes that indicate their current health status. The hero is healthy when their HP is above 0, and will be deceased when their health reaches 0.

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
* **Trine**: side scrolling puzzle game in which 3 characters must work together to progress. The elements of skill usage and character personalization for the attackers are referenced from this game.
* **Gauntlet (1985)**: One of the first dungeon crawlers where the player chooses one of 4 heroes to go through a dungeon with friends/other players. Typical elements of a dungeon crawler are referenced from this game for the attacker side of gameplay.
* **Clash Royale**: mobile player versus player deck building game where the cards in the player's deck determines what can be done. The use of cards and energy limitations are referenced from this game for the defender's side of gameplay.
* **Heroes of Hammerwatch**: rogue-lite action-adventure game in which a party of players progress through a procedurally generated dungeon. The project's dungeon structure and dungeon crawling aspect will be a reference to this game.

### Context of the Work
* This game is developed for Dr. Jacques Carette and all associated teaching assistants for the capstone course SFWRENG 4GP6.
* There will be at least 15 minutes worth of gameplay for review and grading.
* Though the game is being created for a capstone project, the final goal is to make it polished enough to bring to market, which may occur at a later date past the course deadline.
* The target audience for the game are gamers that are aged 13 and up and have a preference to indie, co-op, competitive, strategy and role-playing games. 

## The Scope of the Product

### Product Boundary

#### Attackers
  * **Movement:** Exploring the game world.
  * **Combat:** Fighting the creatures that impede the attacking player's progress.
  * **Interact:** Having presence in the game world. Being able to pick things up.
  * **Strategy:** Create a plan of approach to complete objectives.

#### Defender
  * **Movement:** Keeping watch of different locations within the game world.
  * **Building:** Creating obstacles to impede the attacking player's progress.
  * **Strategy:** Planning around the existing map and adapting to the attackers' movements.

#### Defender (Boss Form)
  * **Movement:** Moving around the final game's level.
  * **Combat:** Fighting head-to-head against the attacking players.
  * **Strategy:** Plan around the attackers' positioning and minion spawn points.

#### All Players
  * **Menu:** Accessing and interacting with game menu items.
  * **View:** View numbers and statistics relevant to the game and its character mechanics.

### Product Use Case (PUC) Table

| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|------------------|--------------|
|  1  | Moving the Camera | Attacking Player, Defending Player (Boss)| 2D position vector (In/Out)            |
|  2  | Moving the in game character | Attacking Player, Defending Player (Boss) | Key Input (In), 2D Position Vector (Out)|
|  3  | Basic Attacks | Attacking Player, Defending Player (Boss) | Key Input (In)   |
|  4  | Using skills | Attacking Player, Defending Player (Boss) | Key Input (In)    |
|  5  | Trigger Environmental Hazard| Attacking Player | Trigger Boolean Value (In)  |
|  6  | Interact with Environment | Attacking Player | Trigger Boolean Value (In)  |
|  7  | Pick up items | Attacking Player | Key Input (In), Data Value Change (Out)   |
|  8  | Use Items | Attacking Player | Key Input (In), Data Value Change (Out)   |
|  9  | Discard Items | Attacking Player | Key Input (In), Data Value Change (Out)   |
|  10  | View Items | Attacking Player | Key Input (In), Window Display(Out)   |
|  11 | View equipped skills   | Attacking Player | Key Input (In), Skill Window (Out) |
|  12 | Unlock New Skills | Attacking Player | Key Input (in), Add to Skill Bank (Out) |
|  13 | View Unlocked skills   | Attacking Player | Key Input (In), Skil Window (Out) |
|  14 | Switch Out Equipped Skills   | Attacking Player | Mouse Input (In), Game Data Change(Out)  |
|  15 | Select Character | Attacking Player | Mouse Input (In), Data Value Change (Out)        |
|  16 | Character Dies | Attacking Player | Hero Life Value (In), Hero Life Boolean Value (Out) |
|  17 | Character Revive | Attacking Player | Hero Life Boolean Value (In), Key Input (In),  Hero Life Boolean Value (Out) |
|  18 | Character Respawn | Attacking Player |  Hero Life Boolean Value (In), Hero Life Value (Out) |
|  19 | View Character Statistics | Attacking Player | Key Input (In), Statistics Window (Out) |
|  20 | View defending monster health | Attacking Player | System Display (Out) |
|  21 | View current objectives | Attacking Player | Key Input (In), Quest Window (Out)   |
|  22 | Kill Monsters| Attacking Player | System Notification (Out) |
|  23 | Moving the Camera      | Defending Player | Key Input (In), 2D Position Vector (Out)|
|  24 | Purchase Cards  | Defending Player | Mouse Input (In), Game Data Change (Out) |
|  25 | View Cards in Hand  | Defending Player | System Display (out) |
|  26 | Switch out Cards from deck | Defending Player | 3D Position Vector (In)|
|  27 | Draw Cards From Deck  | Defending Player | 3D Position Vector (In)|
|  28 | Select Card for Placement    | Defending Player | Mouse Input (In), System Display Change (Out) |
|  29 | Summon minions  | Defending Player | 3D Position Vector (In)|
|  30 | Create traps      | Defending Player | 2D Position Vector (In)    |
|  31 | Create environmental Effect  | Defending Player | 2D Position Vector (In) |
|  32 | Create Structures         | Defending Player | 2D Position Vector (In)    |
|  33 | Use Target Curses          | Defending Player | 2D Position Vector (In)    |
|  34 | Use Global Curses          | Defending Player | 2D Position Vector (In)    |
|  35 | View World/Level | Defending Player | Key Input (In), System Display (Out)  |
|  36 | View Accumulated Energy | Defending Player | System Display (Out) |
|  37 | Generation Destroyed | Defending Player | System Notification (Out) |
|  38 | View Currency         | All Players | System Display (Out) |
|  39 | View Health | All Players |System Display (Out)|
|  40 | Switch Game Phases   | All Players | Level Status Boolean (In), Load new level (Out) |
|  41 | Search for a Match | All Players |  Mouse Input (In), Keyboard Input (In) |
|  42 | Start new Match | All Players | Mouse Input (In), Load Level (Out) |
|  43 | Join a Match | All Players | Mouse Input (In), Load Level (Out)    |
|  44 | Transition Between Levels         | All Players | level Status Boolean (In), Load next scene (out) |
|  45 | Finish a Match         | All Players | level Status Boolean (In), Load next scene (out) |
|  46 | Exiting a Match        | All Player | Mouse Input (In), Key Input (In), Load Menus (Out) |
|  47 | Exit Game         | All Players | Key Input (In), Mouse Input (In) |
|  48 | Change Game Settings         | All Players | Key Input (In)|
|  49 | View Help        | All Players | Key Input (In) |



### Individual Product Use Cases

|   PUC No. 1   | Event: Moving the Camera            |
|---------------|:-------------------|
| Trigger       | The Player's character moves. |
| Preconditions | The player is control of a character. |
| Procedure     | 1. Get new position of the character.  2. Align Camera position with player's position. |
| Outcome       | The Camera becomes aligned with the character. |

|   PUC No. 2   | Event:  Moving the in game character           |
|---------------|:-------------------|
| Trigger       | The corresponding key inputs to character movement is pressed. |
| Preconditions | The player has control over the character to be moved.         |
| Procedure     | 1. Obtain the input key id. 2. Move character by a predetermined amount. |
| Outcome       | The character controlled by the player is moved a certain increment in the desired direction. |

|   PUC No. 3   | Event: Basic Attacks           |
|---------------|:-------------------|
| Trigger       | Key input by attacking player. |
| Preconditions | The player is in control of a single character. |
| Procedure     | 1. Get direction that the character is facing. 2. Play the proper animation corresponding to the attack. 3. Damage to nearby minions is calculated accordingly.|
| Outcome       | The basic attack of the controlled character is performed. |

|   PUC No. 4   | Event: Using skills |
|---------------|:-------------------|
| Trigger       | Key input by a player. |
| Preconditions | A skill is equipped to a character a player controls.   |
| Procedure     | 1. Determine which skill is activated. 2. Perform the ability with the specified parameters of the skill. 3. Display the corresponding graphic components.|
| Outcome       | The skill is performed.|

|   PUC No. 5   | Event: Trigger Environmental Hazard |
|---------------|:-------------------|
| Trigger       | The attacking player steps on a specified terrain type.|
| Preconditions | The terrain stepped on is special/enhanced by the defending player. |
| Procedure     | 1. Determine the terrain type. 2. Activate the function of the terrain. |
| Outcome       | The function of the given terrain type is activated. |

|   PUC No. 6   | Event: Interact with Environment |
|---------------|:-------------------|
| Trigger       | Attacking player performs key input near functional environment. |
| Preconditions | In dungeon phase. |
| Procedure     | 1. Determine proximity to environment piece. 2. Activate the function of the terrain. |
| Outcome       | The function of the environment piece is activated.  |

|   PUC No. 7   | Event: Pick up item |
|---------------|:-------------------|
| Trigger       | Key input by attacking player. |
| Preconditions | The attacking player's character is within proximity of an item. |
| Procedure     | 1. Determine what object is closest to the player character. 2. Remove the item from the scene. 3. Add the corresponding item attributes to the player's inventory. |
| Outcome       | An item is added to the player's inventory. |

|   PUC No. 8   | Event:  Use Item |
|---------------|:-------------------|
| Trigger       | Key input by player with equipment in inventory. |
| Preconditions | Item is held by player.                  |
| Procedure     | 1. Determine Item activated. 2. Activate effect with specified parameters. |
| Outcome       | The item effect comes in play. |

|   PUC No. 9   | Event: Discard Items |
|---------------|:-------------------|
| Trigger       | Key Input by player with item context.               |
| Preconditions | In inventory Screen/Menu                   |
| Procedure     | 1. Determine Item chosen. 2. Delete item from data. |
| Outcome       | Item is removed from player use and play. |

|   PUC No. 10   | Event: View items |
|---------------|:-------------------|
| Trigger       | Key Input by player.            |
| Preconditions | In dungeon phase.    |
| Procedure     | 1. Open screen to display items.|
| Outcome       | Player can view held items.. |

|   PUC No. 11   | Event: View equipped skills           |
|---------------|:-------------------|
| Trigger       | In Game  |
| Preconditions | Skills are equipped.  |
| Procedure     | 1.Display skills equipped. |
| Outcome       | The player can now see their current equipped skills.       |

|   PUC No. 12   | Event: Unlock New Skills           |
|---------------|:-------------------|
| Trigger       | Launching Dungeon Crawl Phase of game.  |
| Preconditions | Skills are equipped to current controlled character.  |
| Procedure     | 1. Determine which slots attach to what skills. 2. Render on screen for player viewing .  |
| Outcome       | The attacking player is now able to see what abilities are available at any given moment.       |

|   PUC No. 13   | Event: View unlocked Skills           |
|---------------|:-------------------|
| Trigger       | Key input by player. |
| Preconditions | In a match. |
| Procedure     | 1. Open display listing all unlocked skills..  |
| Outcome       | The attacking player is now able to see what abilities are unlocked at any given moment.       |

|   PUC No. 14   | Event:  Switch out equipped skills            |
|---------------|:-------------------|
| Trigger       | Two mouse clicks with delay in-between.                  |
| Preconditions | In the intermediate phase between dungeon levels.                  |
| Procedure     | 1. Determine which skills are selected. 2. Remove skill that is equipped to character. 3. Attach new selected skill to character.                  |
| Outcome       | A new skill is gained by the player.  |

|   PUC No. 15   | Event: Select Character          |
|---------------|:-------------------|
| Trigger       | Mouse input                  |
| Preconditions | In the pre phase of the game, at game match start.  |
| Procedure     | 1. Determine which hero is selected by the player. 2. Assign character to player for control.                  |
| Outcome       | The attacking player now has an character to control in the match.                  |


|   PUC No. 16   | Event: Character Dies           |
|---------------|:-------------------|
| Trigger       | Revive timer runs to zero or character health reaches zero.                  |
| Preconditions | No extra lives left for attackers.                 |
| Procedure     | 1. Remove the character/hero from play.                 |
| Outcome       | The attacking players move towards a lose state.                  |

|   PUC No. 17   | Event: Character Revive           |
|---------------|:-------------------|
| Trigger       | Interaction between a downed character and an alive character.                  |
| Preconditions | Both characters must be within proximity to each other. One of the characters must have more than zero hit points.                  |
| Procedure     | 1. Bring the downed character to a playable state. 2. Give the newly revived player hit points to continue playing.                  |
| Outcome       | The downed player becomes able to join the match again without loss to the team.                  |

|   PUC No. 18   | Event: Character Respawn           |
|---------------|:-------------------|
| Trigger       | Revive timer runs out.                  |
| Preconditions | There are lives left for the attackers.                 |
| Procedure     | 1. Remove old character avatar from scene. 2. Re-add the character in different location in the game world. 3. Deduct 1 life from the lives pool of the attacking team. 4. All player to resume control of character.               |
| Outcome       | Allows a killed character's player to continue playing.                  |

|   PUC No. 19   | Event: View Character Statistics           |
|---------------|:-------------------|
| Trigger       | Key input by attacking player.        |
| Preconditions | Player is in a match.                 |
| Procedure     | 1. Determine which character corresponds to the player. 2. Display the status window for the player.  |
| Outcome       | The player gets to view their hero's stats and attributes.                  |

|   PUC No. 20   | Event: View defending monster health |
|---------------|:-------------------|
| Trigger       | Monster receives damage. |
| Preconditions | Player is on the attacker's side.                  |
| Procedure     | 1. Perform damage calculations. 2. Display health to attacking players.                  |
| Outcome       | The attacking players can better target and plan around defending player's minions.                  |

|   PUC No. 21   | Event: View current objectives            |
|---------------|:-------------------|
| Trigger       | Button press from players.                 |
| Preconditions | The player is on the attacking side.                  |
| Procedure     | 1. Display current quest objectives for the dungeon.                  |
| Outcome       | The player can now see available objectives in the game world.     |


|   PUC No. 22   | Event: Kill Monsters           |
|---------------|:-------------------|
| Trigger       | Monster health dropping to 0.          |
| Preconditions | The player is on the attacking side.                |
| Procedure     | 1. Delete model from rendering.                  |
| Outcome       | The monster is destroyed and out of play.   |          


|   PUC No. 23   | Event: Moving the Camera           |
|---------------|:-------------------|
| Trigger       | Desire to move camera indicated by defending player. |
| Preconditions | Playing as a defender, not in boss mode.                  |
| Procedure     | 1. Determine direction indicated by the player. 2. Increment the camera position by a certain amount.                  |
| Outcome       | The camera for the defender now presents a different view.                  |

|   PUC No. 24   | Event:  Purchase Cards           |
|---------------|:-------------------|
| Trigger       | Mouse input.                  |
| Preconditions | In the deck building phase before main content of match or in intermittent phase.    |
| Procedure     | 1. Determine which card is selected. 2. Add a copy to player deck.                  |
| Outcome       | The player adds a card to their tool set for the match.                  |

|   PUC No. 25  | Event:  View Cards in hand            |
|---------------|:-------------------|
| Trigger       | In Game                  |
| Preconditions | Playing as defending, in Dungeon phase.                 |
| Procedure     | 1. Determine cards in hand. 2. Render Appropriate display for player.       |
| Outcome       | The player sees their hand for play.                |

|   PUC No. 27  | Event:  Switch Out Cards from Deck|
|---------------|:-------------------|
| Trigger       | Mouse Input by player.                 |
| Preconditions | Playing as defending, in intermittent phase.                 |
| Procedure     | 1. Determine cards in hand. 2.Determine selected cards. 3. Switch game data/positioning.       |
| Outcome       | The player modifies their deck.                 |

|   PUC No. 28   | Event: Select Card for placement           |
|---------------|:-------------------|
| Trigger       | Mouse Click Input                  |
| Preconditions | In the Dungeon/defending portion of the game.                  |
| Procedure     | 1. Determine which card is selected via screen coordinates. 2. Set card as context focus.                  |
| Outcome       | The player now has a card active that they now can use. |

|   PUC No. 29   | Event: Summon minions            |
|---------------|:-------------------|
| Trigger       | A position in the game world is selected.                  |
| Preconditions | A Minion Card is selected by the Defender.                  |
| Procedure     | 1. Determine the location in the game world that is selected. 2. Create minion in location selected as per card descriptions and parameters. |
| Outcome       | A new minion is now in the game world impeding progress of the attacking team.                 |

|   PUC No. 30   | Event: Create traps           |
|---------------|:-------------------|
| Trigger       | A position in the game world is selected.                  |
| Preconditions | A Trap card is selected by the Defender.                  |
| Procedure     | 1. Determine the location in the game world that is selected. 2. Alter terrain type to trap at the specified location. |
| Outcome       | A trap is now in the game world which is designed to stop the attacking players.                  |

|   PUC No. 31   | Event: Create environmental Effect           |
|---------------|:-------------------|
| Trigger       | A position in the game world is selected.                  |
| Preconditions | An Environmental ability card is selected by the Defender.                  |
| Procedure     | 1. Determine the location in the game world that is selected. 2. Create the desired environmental effect in the specified location.                  |
| Outcome       | There is now a new obstacle the attacking players must bypass.                  |

|   PUC No. 32   | Event: Create Structures           |
|---------------|:-------------------|
| Trigger       | A position in the game world is selected.                  |
| Preconditions | A Structure card is selected by the Defender.                  |
| Procedure     | 1. Determine the location in the game world that is selected. 2. Create the structure determined by the card at the specified location.                  |
| Outcome       | A new structure will now be found in the game world.                  |

|   PUC No. 33   | Event: Use Target Curses           |
|---------------|:-------------------|
| Trigger       | Mouse Input                 |
| Preconditions | A Targeted Curse card is selected by the Defender.                  |
| Procedure     | 1. Determine the location in the game world that is selected. 2. Alter selected character stats.  |
| Outcome       | A curse is now affecting the attacking players now in the game world which is designed to hinder the attacking players.  |

|   PUC No. 34   | Event: Use Global Curses           |
|---------------|:-------------------|
| Trigger       | Mouse Input                 |
| Preconditions | A global Curse card is selected by the Defender.                  |
| Procedure     | 1. Apply specified effect to all attacking player characters.  |
| Outcome       | A curse is now affecting the attacking players now in the game world which is designed to hinder the attacking players.  |

|   PUC No. 35   | Event: View World/Level           |
|---------------|:-------------------|
| Trigger       | Key press is activated by the defending player.                  |
| Preconditions | In a dungeon floor and not an intermediate floor.                  |
| Procedure     | 1. Display a map to the player of the current environment.                  |
| Outcome       | The defending player is now able to see the game level as a whole map.                  |

|   PUC No. 36   | Event: View Accumulated  energy           |
|---------------|:-------------------|
| Trigger       | Game event caused system.                  |
| Preconditions | In a dungeon floor and not an intermediate floor. Playing as a defender.                  |
| Procedure     | 1. Display energy as visual element to player.                 |
| Outcome       | The defending player is now able to see energy available for play. |

|   PUC No. 37 | Event: Generation Destroyed  |
|---------------|:-------------------|
| Trigger       | Game event caused by attacking players.                  |
| Preconditions | In a dungeon floor and not an intermediate floor. Playing as a defender.                  |
| Procedure     | 1. Display notification to defending player.               |
| Outcome       | The defender now knows there is a destroyed resource facility in the game world.  |

|   PUC No. 38 | Event: View Currency  |
|---------------|:-------------------|
| Trigger       | Getting in game.               |
| Preconditions | In a dungeon floor and not an intermediate floor. Playing as a defender.  |
| Procedure     | 1. Display currency counter to defending player.               |
| Outcome       | The defender now knows how much currency they possess.  |


|   PUC No. 39 | Event: View health |
|---------------|:-------------------|
| Trigger       | Getting in game.  |
| Preconditions | In a dungeon floor and not an intermediate floor.  |
| Procedure     | 1. Display health counter to player or respective characters.               |
| Outcome       | The players now knows how much health they possess.  |

|   PUC No. 40   | Event: Switch Game Phases           |
|---------------|:-------------------|
| Trigger       | Game Phase Completion, Game State Change.                  |
| Preconditions | Current Stage/Phase Complete.                  |
| Procedure     | 1. Determine what the next phase to load. 2. Load next scene.                  |
| Outcome       | Progression of the match.                  |

|   PUC No. 41   | Event: Search for a Match           |
|---------------|:-------------------|
| Trigger       | Key inputs by the player in the main menu.                  |
| Preconditions | In the Main menu of the game.                  |
| Procedure     | 1. Set up query for all available servers. 2. List connections for the player to join. |
| Outcome       | Player is able to see all active games.                 |

|   PUC No. 42   | Event: Start new Match           |
|---------------|:-------------------|
| Trigger       | Selecting the correct menu items to initiate a match.                  |
| Preconditions | In the main menus of the game.                  |
| Procedure     | 1. Launch loading screen for player. 2. Load match pre-phase scene. 3. Wait for additional players to join.               |
| Outcome       | A match is started.                   |

|   PUC No. 43   | Event: Join a Match           |
|---------------|:-------------------|
| Trigger       | Mouse input when selecting menu items from the main menu screen.                  |
| Preconditions | Not in a game.                  |
| Procedure     | 1. Launch a loading screen for the player. 2. Access server. 3. Load pre-phase scene with other players.                  |
| Outcome       | Player filled out vacant slot in game.                  |

|   PUC No. 44   | Event: Transition Between Levels           |
|---------------|:-------------------|
| Trigger       | Level completion state reached.                  |
| Preconditions | In game, not at boss phase.                  |
| Procedure     | 1. Save current player progress. 2. Load new scene with saved stats.                  |
| Outcome       | Bringing players over to new levels/dungeons.                  |

|   PUC No. 45   | Event: Finish a Match           |
|---------------|:-------------------|
| Trigger       | End Game booleans set.                  |
| Preconditions | In a match. End game conditions met between all participating players.                  |
| Procedure     | 1. Display game status and winners. 2. Exit match. 3. Return to main menu.                  |
| Outcome       | Game is complete.                  |

|   PUC No. 46   | Event: Exiting a Match            |
|---------------|:-------------------|
| Trigger       | Mouse click while in menus.                  |
| Preconditions | In game accessing the in game menu.                  |
| Procedure     | 1. Disconnect player from server. 2. Return quitting player to main menu screen.                  |
| Outcome       | Player exits game and is back on the main menu.                  |

|   PUC No. 47   | Event: Exit Game            |
|---------------|:-------------------|
| Trigger       | Menu navigation and selection.                  |
| Preconditions | In the main menu screen.                  |
| Procedure     | 1. Close game program.                  |
| Outcome       | Player is not in the game system anymore.                  |

|   PUC No. 48   | Event: Change Game Setting           |
|---------------|:-------------------|
| Trigger       | Key input.                  |
| Preconditions | In the main menu screen.                  |
| Procedure     | 1. Display Game options.                  |
| Outcome       | Player is able to change game options.             |

|   PUC No. 49   | Event: View Help           |
|---------------|:-------------------|
| Trigger       | Menu navigation and selection.                  |
| Preconditions | In the main menu screen.                  |
| Procedure     | 1. Display controls and additional information.                  |
| Outcome       | Player becomes educated on the game.                  |



<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 3. FUNCTIONAL REQUIREMENTS -->

## Functional Requirements

### Core Mechanics

#### Attacker Mechanics

##### Pre-match Setup

| ID: FR-1        | Type: Functional (Attacker - Pre-match Setup)                     |
|:----------------|:------------------------------------------------------------------|
| PUC: 14         | Originator: Thien Trandinh (Oct 15, 2018)                         |
| Test Cases      | ST-AP1                                                            |
| Description     | The attacking players must be able to customize their hero by selecting 3 skills from a list. |
| Rationale       | The player should be allowed to customize their hero to fit their play style. |
| Fit Criterion   | Upon the start of a new game, the system will present a list of available starter skills that the player can choose from. The player will select 3 different skills from the list based on their preferred play style, and their hero will adopt the 3 chosen skills. |
| Priority        | High                                                              |

| ID: FR-2        | Type: Functional (Attacker - Pre-match Setup)                     |
|:----------------|:------------------------------------------------------------------|
| PUC: 15         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | ST-AP2                                                            |
| Description     | The attacking players must be able to choose the appearance of the heroes. |
| Rationale       | The player should be allowed to customize their hero's appearance to suit their taste. |
| Fit Criterion   | Upon the start of a new game, the system will present a random appearance for each hero. The player will be able to cycle through all preset appearances to select their desired look before the start of the game. |
| Priority        | Low                                                              |

##### In-Game Mechanics

| ID: FR-3        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | UT-MM3, UT-MM4                                                    |
| Description     | The number of heroes in the game must be 3.                       |
| Rationale       | In order to have a sense of co-operation within the attacking party and to realistically and fairly achieve the attacker's objectives, 3 heroes should be present in the game. |
| Fit Criterion   | There will always be 3 heroes active and present in the game at all times. |
| Priority        | High                                                              |

| ID: FR-4        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 2          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | UT-CM1, UT-CM2, UT-CM3, UT-CM4, UT-CM5, UT-CM6, ST-AI1, ST-AI2, ST-AI3, ST-AI4 |
| Description     | The playable characters shall perform 2D movement including: up, down, left, right. |
| Rationale       | Character movement is an essential part of gameplay, and is necessary to give the players a sense of control and their presence in the game world. |
| Fit Criterion   | The attacker players can request character movement anytime during the main phase of game. |
| Priority        | Very High                                                              |

| ID: FR-5        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 6          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-AI14                                                           |
| Description     | The heroes shall be able to interact with other objects during the game. |
| Rationale       | Object interaction is an essential part of the gameplay. Players must be able to interact with objects in order to complete their objective and perform actions. |
| Fit Criterion   | Users can interact with usable objects with their controlled heroes anytime during the game play when available and when they meet the required conditions to perform the interaction. |
| Priority        | Very High                                                               |

| ID: FR-6        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A        | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | UT-C1, ST-C6                                                      |
| Description     | The heroes must gain currency upon overcoming an obstacle.        |
| Rationale       | The currency system is essential to unlocking tools that help with character progression. Therefore, a means of gaining currency is necessary. |
| Fit Criterion   | Heroes whom overcome obstacles such as disarming a trap or defeating minions will be rewarded with a set amount of currency depending on the difficulty and strength of the obstacle. The system will keep track of the currency of each hero. |
| Priority        | High                                                              |

| ID: FR-7        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 44         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-AI15                                                           |
| Description     | The attacking players shall be able to open doors to access different areas. |
| Rationale       | Accessing different areas is essential to the game's progression. Therefore, performing the necessary mechanic to access the next stage is necessary. |
| Fit Criterion   | The state of the doors and the currently accessible rooms or floor will change depending on the player's actions. |
| Priority        | Very High                                                         |

| ID: FR-8        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 19         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-AI16                                                           |
| Description     | The system must be able to display the currently controlled hero's status window where players can see their items and statistics. |
| Rationale       | The status window is an essential component of allowing players to review their statistics and items currently held. Players will have the ability to interact with their items during gameplay through this window. |
| Fit Criterion   | When the user selects the respective menu option or hotkey setting, the status window will open. The system will keep track of items that the hero has gained or lost during gameplay, as well as current hero statistics. |
| Priority        | High                                                              |

| ID: FR-9        | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 21         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Case       | UT-HC2, ST-AS2, ST-AS6, ST-AS7                                    |
| Description     | The system must be able to display the objectives list for the attackers. |
| Rationale       | The objective list is necessary to help reinforce the player's goal. |
| Fit Criterion   | The objectives list will always be on-screen during gameplay when in effect.  |
| Priority        | High                                                              |

| ID: FR-10       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 11         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Case       | UT-HC2, ST-AS2, ST-AS6, ST-AS8                                            |
| Description     | The system must always display the equipped skills of the hero.   |
| Rationale       | Skills are a necessary component of the combat mechanic. Players need to know the equipped skills they have to be aware of their possible next actions and to aid in their decision making. |
| Fit Criterion   | All equipped skills of the currently controlled hero will always be displayed on-screen to the attacker player during parts of gameplay which have combat components. |
| Priority        | High                                                              |

| ID: FR-11       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 11         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Case       | UT-HC2, ST-AS2, ST-AS6, ST-AS9                                            |
| Description     | The system must be able to display the cool-down time of the hero's equipped skills. |
| Rationale       | Skills are a necessary component of the combat mechanic. Players must be aware of the status of their equipped skills in order to know which actions are available to them at the moment. |
| Fit Criterion   | All equipped skills of the currently controlled hero with their cool-down status will always be displayed on-screen to the attacker player during parts of gameplay which have combat components. |
| Priority        | High                                                              |

| ID: FR-13       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 13         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | ST-AI17                                                           |
| Description     | The system must be able to display the hero's skill bank.         |
| Rationale       | The skill bank is an essential component of skill and character progression in the game. Players will need to access a display of their skill bank in order to know which skills are already unlocked by their character, and which ones have yet to be unlocked, including the cost to unlock them. This will aid in the players' decision making. |
| Fit Criterion   | When the user selects the respective menu option or hotkey setting, the skill bank window will open displaying all skills learnable to the hero. |
| Priority        | Medium                                                            |

| ID: FR-14       | Type: Functional (Attacker - In-Game Mechanics)                    |
|:----------------|:------------------------------------------------------------------|
| PUC: 12         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases       | UT-AM2, ST-AI20                                            |
| Description     | The attacker player must be allowed to unlock new skills of their hero. |
| Rationale       | New skills are an essential component of character progression in the game. |
| Fit Criterion   | When the attacker player selects to unlock a new skill from the skill bank and the controlled hero meets the requirements to unlock the new skill, the required resources will be consumed, the wanted skill will be unlocked, and it will become equipable to the hero. |
| Priority        | Medium                                                            |

| ID: FR-15       | Type: Functional (Attacker - In-Game Mechanics)                    |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A      | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases       | UT-SK1                                            |
| Description     | Each skill must have an associated tier number describing its strength. |
| Rationale       | Tiered skills help incite a better sense of progression, as higher tiered skills result in more powerful skills. As the game progresses, heroes feel that they become stronger by unlocking higher tiered skills. |
| Fit Criterion   | Each skill will have a predetermined associated tier number attached to it relating to its associated strength. This tier information will be visible in the skill bank. |
| Priority        | Medium                                                            |

| ID: FR-16       | Type: Functional (Attacker - In-Game Mechanics)                    |
|:----------------|:-------------------------------------------------------------------|
| PUC: N/A         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | UT-C2, ST-AI20, ST-AI21                                            |
| Description     | Locked skills must require necessary resources and qualifications to be achieved before being unlocked. |
| Rationale       | New skills should not be unlocked unless earned by the hero. This instills a sense of accomplishment in the player's progression thus far, and prevents unlocking strong skills too early on in the game to ensure fairness. |
| Fit Criterion   | Locked skills will require a predetermined amount of currency and current level of the dungeon in order to be unlocked, depending on the tier of the skill. For example, the higher tiered a skill is, the more costly the skill will be. Additionally, higher tiered skills cannot be unlocked until higher levels of the dungeon. Once the hero fulfills these requirements, the skill will be available for unlocking. |
| Priority        | Medium                                                            |

| ID: FR-17       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases       | UT-AM1, UT-AM2, UT-AM3                                            |
| Description     | The hero must be able to equip up to 4 available skills.          |
| Rationale       | The hero should have an upper limit on the amount of skills they can currently equip in order to limit their skill usage in game and ensure fairness. |
| Fit Criterion   | The attacker player can drag skills from the skill bank window to the on-screen skill display in order to equip them to the currently controlled hero. The on-screen skill display will only show 4 icons, and hold up to a maximum of 4 skills at a time. |
| Priority        | High                                                              |

| ID: FR-18       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 3          | Originator: Thien Trandinh (Oct 15, 2018)                         |
| Test Cases      | ST-AI5                                                            |
| Description     | The hero must be able to perform a basic attack.                  |
| Rationale       | The player must have a basic way of damaging enemies to kill them or break obstacles in order to achieve their objectives. |
| Fit Criterion   | Upon the attacker player pressing a hotkey set to attack, the currently controlled hero will perform their basic attack.  |
| Priority        | High                                                              |

| ID: FR-19       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 4          | Originator: Thien Trandinh (Oct 15, 2018)                         |
| Test Case       | UT-AM4, ST-AI6, ST-AI17, ST-AI18, ST-AI9	                      |
| Description     | The hero must be able to perform their equipped skill moves.      |
| Rationale       | The players must be able to use the skills they selected for their hero. These skills are necessary to give the players a sense of character customization and individuality to each hero, as well as to use the skill's utility and power to help them achieve their objective. |
| Fit Criterion   | Upon the attacker player pressing a hotkey set to a skill, the currently controlled hero will perform the respective skill. |
| Priority        | High                                                              |

| ID: FR-20       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A        | Originator: Zihao Chen (Oct 18, 2018)                             |
| Test Case       | ST-AS3, UT-CS1	                                              |
| Description     | The attackers will spawn with full HP of 100 health points.       |
| Rationale       | This function is the enforcement of game rules and a core mechanic of the game's combat system. |
| Fit Criterion   | When the system spawns the heroes, it will spawn them with full 100 HP. |
| Priority        | High                                                              |

| ID: FR-21       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 8          | Originator: Zihao Chen (Oct 18, 2018)                             |
| Test Case       | ST-AI10, ST-AI11, ST-AI12                                         |
| Description     | Health of heroes can be recovered through the use of health recovery items. |
| Rationale       | This function is a core mechanic of the combat system and serves as an additional tool the attacker gameplay. |
| Fit Criterion   | Upon use of an item that regenerates health, the hero will gain the amount of health associated with the item, with a cap of 100 HP for the hero. |
| Priority        | High                                                              |

| ID: FR-22       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 16         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Case       | UT-HC1, ST-AS4, ST-AS5, ST-AS10, ST-C5                            |
| Description     | A hero whose health has reached 0 must die.                       |
| Rationale       | In order to incite a sense of penalty to the attacker players, heroes whom have run out of health should die. |
| Fit Criterion   | When the health of a hero has reached 0 or below, the hero will assume a state of death. |
| Priority        | Very High                                                         |

| ID: FR-23       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A        | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Case       | UT-HC1, ST-AI13, ST-AI19                                          |
| Description     | Upon the death of a hero, they will no longer be controllable until respawned. |
| Rationale       | In order to incite a sense of penalty to the attacker players, heroes whom have died should not be controllable for a set amount of time. |
| Fit Criterion   | When a hero has died, they will remain inactive and uncontrollable in the game for a set period of time. |
| Priority        | High                                                              |

| ID: FR-24       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 18         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Case       | ST-AS11, UT-C2	                                              |
| Description     | A hero who has died must respawn again if the win condition has not yet been met. |
| Rationale       | In order to progress the game and reset the attacker side's available actions, deceased heroes must return to the game as a healthy and controllable unit. |
| Fit Criterion   | If the win condition has not been met as a result of a hero's death and their inactive period of time has passed, the hero will respawn on the current level of the game at a predetermined safe respawn location. |
| Priority        | Very High                                                         |

| ID: FR-25       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 17         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | ST-AI18                                                           |
| Description     | The attacker players controlling a healthy hero must be able to revive other heroes who have fallen in battle. |
| Rationale       | In order to incite an additional layer of strategical complexity and challenge, attacker players controlling healthy heroes should be able to revive fallen heroes without penalty, but with great challenge in order to ensure fairness. |
| Fit Criterion   | Upon a healthy hero approaching another fallen hero, the healthy hero should be presented the option to revive their fallen comrade. If this option is chosen, the healthy hero will take some amount of time to revive the fallen hero, and if the revival action is seen to completion, the attacker side will receive no penalty and both heroes will be healthy. The fallen hero will return with half health, while the reviving hero will keep their current health status. |
| Priority        | Medium                                                            |

| ID: FR-26       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A        | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Case       | UT-HC2, ST-AS1                                                    |
| Description     | The attacker players will have a limited field of vision.         |
| Rationale       | In order to incite a sense of mystery and ensure fairness between the attacker and defender sides, the attacker players should have a limited view of the map surrounding their hero's location. |
| Fit Criterion   | The field of the view for the attacker player will consist of a cone directly in front of the controlled hero. |
| Priority        | Medium                                                            |

| ID: FR-27       | Type: Functional (Attacker - In-Game Mechanics)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A        | Originator: Zihao Chen (Oct 18, 2018)                             |
| Test Case       | UT-CS3, UT-CS4, UT-CC1, ST-C1, ST-C8                              |
| Description     | The heroes will lose HP when injured by an obstacle.              |
| Rationale       | This function is the enforcement of game rules and a core mechanic of the game. |
| Fit Criterion   | When a malicious obstacle affects a hero, the hero will lose a predetermined amount of HP associated with the damage that the obstacles does. |
| Priority        | High                                                              |
                                                          
#### Defender Mechanics
| ID: FR-28       | Type: Functional (Defender - Mechanics)                        |
|:----------------|:---------------------------------------------------------------|
| PUC: N/A        | Originator: Zihao Chen (Oct 18, 2018)                          |
| Test Cases      | ST-C7, UT-CC1                                                  |
| Description     | The defender boss will lose health from the heroes' attacks during the final boss phase. |
| Rationale       | This function is an enforcement of game rules and a core mechanic of the combat system. |
| Fit Criterion   | Upon heroes' hits on the defender boss, the defender will lose HP relative to the damage done by the heroes' attacks. |
| Priority        | High                                                           |

##### Pre-match Setup

| ID: FR-29     | Type: Functional (Defender - Pre-match Setup)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 21       | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-C3, ST-DP1                                                |
| Description   | The defending player will be given a set amount of currency at the beginning of the game. |
| Rationale     | The player needs resources to prepare their setup for the game, therefore an initial amount is required to allow them to access important features in their gameplay. |
| Fit Criterion | The defending player is given currency at the start of the game. |
| Priority      | High                                                         |

| ID: FR-30     | Type: Functional (Defender - Pre-match Setup)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 21       | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-C1, ST-DP2	                                               |
| Description   | The defending player will have access to their extra currency obtained while playing the game during every pre-match setup phase. |
| Rationale     | The player should be able to utilize their "prizes" for further development of their defenses. |
| Fit Criterion | During the pre-match setup, a defending player is rewarded with currency they have acquired during gameplay. The defender will then be able to use this extra currency to help them achieve victory. |
| Priority      | High                                                         |

##### Deck Mechanics

| ID: FR-31      | Type: Functional (Defender - Deck Mechanics)                |
| :--------------| :-----------------------------------------------------------|
| PUC: 21        | Originator: Thien Trandinh (Oct 15, 2018)                   |
| Test Cases     | ST-DI1, ST-DS5                                              |
| Description    | The player will be able to draft a deck of 8 cards that can be used to defend against the attackers. |
| Rationale      | The means of defense against attackers is a deck of cards, which needs to be made available to the defender. This is a core mechanic to the defender gameplay. |
| Fit Criterion  | The system will present options of cards to the defender, and the defender will be able to draft a deck of 8 cards by picking from the available cards. |
| Priority       | High                                                        |

| ID: FR-32     | Type: Functional (Defender - Deck Mechanics)                 |
| :------------ | :----------------------------------------------------------- |
| PUC: 21       | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | ST-DP2, ST-DP3                                               |
| Description   | The player will be able to buy different cards by spending currency. |
| Rationale     | In order to create secondary objectives for defender gameplay and give the player a sense of progression in their strength, some means of gaining newer and stronger cards must exist. |
| Fit Criterion | A shop will be available listing all available cards in the game, with prices attached to each card. The shop will also display which cards the defender already owns, and which ones the defender does not own. The defending player will be able to purchase cards they do not own in the shop, and if their current amount of currency is sufficient, the cost will be depleted from their balance and the card will become available to them to draft to their deck. |
| Priority      | High                                                         |

| ID: FR-33     | Type: Functional (Defender - Deck Mechanics)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 21        | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-CA1                                               |
| Description   | Different cards will have a different currency cost. The stronger the card is, the more costly it will be. |
| Rationale     | Varying costs in cards with varying strength will add an additional layer to the strategical aspect of defender gameplay, as the defender will need to properly manage their resources. |
| Fit Criterion | The card shop will have predetermined prices attached to each card, depending on how strong the card is. |
| Priority      | High                                                         |

| ID: FR-34      | Type: Functional (Defender - Deck Mechanics)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 24, 26 | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-CA2                                               |
| Description   | Cards must have different tiers, ranging from 1 (weakest) to 3 (strongest). Higher tiered cards will only be purchasable through the card shop, and only at higher floors. |
| Rationale     | In order to incite a sense of progression, higher tiered cards should not be available until later on in the game, at higher levels of the dungeon.  |
| Fit Criterion | Cards will have a predetermined tier attached to them. Tier 1 cards will be available prior to the first level of the dungeon, Tier 2 cards will be available for purchase prior to the second level of the dungeon, and Tier 3 cards will be available for purchase prior to the final boss stage. |
| Priority      | Medium                                                       |

| ID: FR-35      | Type: Functional (Defender - Deck Mechanics)                |
| :--------------|:----------------------------------------------------------- |
| PUC: 24, 26        | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-CA3                                               |
| Description   | A defender's card must either be a minion, curse, trap, or boss effect card. |
| Rationale     | Cards should be divided into 4 diverse types to simplify the gameplay. |
| Fit Criterion | The abilities of cards will be related to one of the four categories of minion, curse, trap, or boss effect, and the category of the card will correspond to their type. The system will present the cards in a stylized manner according to their type. |

| ID: FR-36      | Type: Functional (Defender - Deck Mechanics)  |
| :------------ | :--------------------------------------------- |
| PUC: 24, 26   | Originator: Thien Trandinh (Oct 15, 2018)      |
| Test Cases    | ST-DP4, ST-DI2, ST-DI4, ST-DI5                 |
| Description   | Each defender's card must have some effect.    |
| Rationale     | In order to give the defender a well-rounded experience, every card they use should have some visible effect so that they do not feel cheated when using a resource. |
| Fit Criterion | Every card in the game will produce a visible or audible effect upon use and will affect the game world in some way, either through altering or adding to the game world, or changing a statistic in the game. |
| Priority      | Medium                                         |

| ID: FR-37      | Type: Functional (Defender - Deck Mechanics)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 29        | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-DC1, ST-DI2, ST-DI3                                 |
| Description   | A defender's minion card will spawn an enemy/enemies.        |
| Rationale     | The purpose of a minion card is to spawn an enemy that defends to the dungeon and attacks the attackers. |
| Fit Criterion | Upon use of a minion card, the system will spawn the corresponding entity/entities in the game world with their proper programming and AI to follow and/or attack the attackers. |
| Priority      | High                                                         |

| ID: FR-38      | Type: Functional (Defender - Deck Mechanics)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 30    | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | UT-DC2, ST-DI4                                 |
| Description   | A trap card will spawn some kind of trap to hinder the attackers. |
| Rationale     | The purpose of a trap card is to spawn a trap that hinders the attackers, therefore it should act as expected. |
| Fit Criterion | Upon use of a trap card, the system will spawn the corresponding trap in the game world with its proper programming that hinders the attackers. |
| Priority      | High                                                         |

| ID: FR-39      | Type: Functional (Defender - Deck Mechanics)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 33, 34  | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | ST-DI5                                 |
| Description   | A curse will cause an on-going debilitating effect that hinders the attackers for a set duration. |
| Rationale     | The purpose of a curse card is guarantee a negative effect on the attackers, thus it should act as expected. |
| Fit Criterion | Upon use of a curse card, the system will update the game statistics in order to reflect the effects of the curse card, and will show a visible or audible effect showing that the card's actions have taken place. |
| Priority      | High                                                         |

| ID: FR-40      | Type: Functional (Defender - Deck Mechanics)                |
| :------------ | :----------------------------------------------------------- |
| PUC: 4        | Originator: Zihao Chen (Oct 18, 2018)                    |
| Test Cases    | ST-DP4                                         |
| Description   | A boss effect card will have some effect on the final boss character of the defender for the final boss phase.  |
| Rationale     | In order to personalize defender gameplay and their final boss phase, this requirement is necessary. |
| Fit Criterion | When the defender owns a boss effect card, their final boss character will gain the effect associated with the card, which can be either buffs to the boss or a new skill. |
| Priority      | Medium                                                       |

##### In-Game Mechanics

| ID: FR-41      | Type: Functional (Defender - In-Game Mechanics)             |
| :------------ | :----------------------------------------------------------- |
| PUC: 27        | Originator: Zihao Chen (Oct 12, 2018)                       |
| Test Cases    | ST-DS1                                               |
| Description   | The game shall display a bird's eye view of the game map for the defender. |
| Rationale     | Knowledge of the map is an essential component of the strategical aspect of the defender's game play. |
| Fit Criterion | The defender will see a bird eye's view of the game map during the game. |
| Priority      | High                                                         |

| ID: FR-42      | Type: Functional (Defender - In-Game Mechanics)             |
| :------------ | :----------------------------------------------------------- |
| PUC: 27        | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | ST-DI7                                 |
| Description   | The defender must be able to move camera view around the game map. |
| Rationale     | The defender should be allowed to check the current status of the game map at all times, as it is important information to the defender. |
| Fit Criterion | When the defender moves their cursor to the edge of their screen, the camera will move at a constant speed towards the direction the cursor is at. When the defender moves the cursor away from the edge of the screen, the camera will stop moving. |
| Priority      | High                                                         |

| ID: FR-43     | Type: Functional (Defender - In-Game Mechanics)              |
| :------------ | :----------------------------------------------------------- |
| PUC: 22        | Originator: Zihao Chen (Oct 12, 2018)                        |
| Test Cases    | ST-DS2, ST-DS3                                               |
| Description   | The system must always display the cards available to the defender player. |
| Rationale     | The defender player needs to know the cards they own and their availability in order to be aware of their possible next actions and to aid in their decision making. |
| Fit Criterion | The cards including their availability will always be displayed on-screen during defending gameplay. |
| Priority      | High                                                         |

| ID: FR-44     | Type: Functional (Defender - In-Game Mechanics)             |
| :------------ | :----------------------------------------------------------- |
| PUC: 22        | Originator: Zihao Chen (Oct 12, 2018)                        |
| Test Cases    | ST-DS2, ST-DS3, ST-DS4                                       |
| Description   | The system must display the energy bar of the defender.      |
| Rationale     | Energy is a core mechanic of the defender's strategical gameplay. The defender player will need to access its status in order to help with their decision making of their future actions. |
| Fit Criterion | The energy bar and its status will be displayed on-screen at all times to the defender during defending gameplay. |
| Priority      | High                                                         |

| ID: FR-45     | Type: Functional (Defender - In-Game Mechanics)             |
| :------------ | :----------------------------------------------------------- |
| PUC: 22        | Originator: Zihao Chen (Oct 12, 2018)                        |
| Test Cases    | ST-DI6                                 |
| Description   | The system must only allow a defender's card to be used when the necessary energy is available. |
| Rationale     | To ensure fair gameplay, the use of defender cards must be limited to a reasonable interval. |
| Fit Criterion | When the defender attempts to use a card and the amount of available energy is sufficient for the card's cost, the system will consume the necessary amount of energy and perform the card's effects in the game. |
| Priority      | High                                                         |

| ID: FR-46      | Type: Functional (Defender - In-Game Mechanics)             |
| :------------ | :----------------------------------------------------------- |
| PUC: 28        | Originator: Thien Trandinh (Oct 15, 2018)                    |
| Test Cases    | ST-DS1                                               |
| Description   | The defender must be able to see the heroes at all times during gameplay. |
| Rationale     | The defender should be given knowledge of what the heroes are doing in order to strategize against them. |
| Fit Criterion | The system will display the all heroes' avatars and their actions on the game map that is visible to the defender. |
| Priority      | High                                                         |

| ID: FR-47        | Type: Functional (Defender - In-Game Mechanics)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 34         | Originator: Thien Trandinh (Oct 15, 2018)                             |
| Test Cases      | ST-DB1, ST-DB2, ST-DB3, ST-DB4                                          |
| Description     | The defender must be able to move the final boss during the boss phase. |
| Rationale       | The player should be able to move their character during the boss phase as it is a core mechanic of defender gameplay as the final boss. |
| Fit Criterion   | Upon input of directional keys from the defender, the final boss character will move accordingly in a 2D manner corresponding to up, down, left, and right. |
| Priority        | High                                                              |

| ID: FR-48        | Type: Functional (Defender - In-Game Mechanics)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 34         | Originator: Thien Trandinh (Oct 15, 2018)                             |
| Test Cases      | ST-DB5                                                            |
| Description     | The defender must be able to attack as the final boss during the boss phase. |
| Rationale       | The player should be able to attack with their character during the boss phase, as it is a core combat mechanic of the defender gameplay during the boss phase. |
| Fit Criterion   | Upon input of a key from the defender corresponding to attack, the boss character will immediately perform an attack move. |
| Priority        | High                                                              |

| ID: FR-49        | Type: Functional (Defender - In-Game Mechanics)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 34         | Originator: Thien Trandinh (Oct 15, 2018)                             |
| Test Cases      | ST-DB6, ST-DB7                                                    |
| Description     | The defender must be able to use skills as the final boss during the boss phase. |
| Rationale       | The player should be able to cast their acquired skills as it helps give them a sense of a personalized boss character with skills suited to their play-style. |
| Fit Criterion   | Upon input of a key from the defender corresponding to a skill, the boss character will immediately perform the corresponding skill. |
| Priority        | High                                                              |

#### Primary Gameplay Mode

| ID: FR-50        | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 40         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Description     | The first phase following the pre-match setup phase must be the dungeon-crawling phase for two iterations. |
| Rationale       | The game's storyline progresses in a way that heroes initially start off invading the dungeon, thus translating to the dungeon-crawling phase. |
| Fit Criterion   | Following an initial and necessary pre-match setup phase, the system will start the dungeon-crawling phase. The dungeon-crawling phase will occur twice (once for each level), with a pre-match setup phase in-between. |
| Priority        | Very High                                                         |

| ID: FR-51       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 40, 44         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Description     | The final phase must be the final boss phase.                     |
| Rationale       | The game's storyline progresses in a way that heroes end up fighting the final boss of the dungeon in order to achieve their final objective. |
| Fit Criterion   | Following all other phases, the system will finally initialize the final boss phase. |
| Priority        | Very High                                                         |

| ID: FR-52       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 29         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | UT-DC1, ST-DI2                                                            |
| Description     | The system shall be able to spawn minions.                        |
| Rationale       | Minions are a necessary component of the combat mechanics of the game, and an essential strategical tool for the defender. |
| Fit Criterion   | The system will spawn minions as directed by the defender according to previously scripted quantity and attributes. |
| Priority        | High                                                              |


| ID: FR-53       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 29         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-C9                                                             |
| Description     | The minions spawned by the defender must be able to automatically follow and attack opposing players. |
| Rationale       | Minions are a necessary component of the game. Their actions are a constituent factor in their existence and impact on gameplay. |
| Fit Criterion   | The system shall know the heroes' real-time location and the AI will control minions to automatically follow and attack them. |
| Priority        | High                                                              |

| ID: FR-54       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 3, 4, 22   | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | UT-CS3, UT-CS4                                                    |
| Description     | The system shall correctly calculate damage of characters during a fight. |
| Rationale       | Damage is an essential component of combat mechanics, and will need to be properly calculated fairly as the game progresses in order to give the player a sense of accomplishment and fairness. |
| Fit Criterion   | The system will analyze character attributes and a combination of other factors to calculate the resulting damage using predetermined rules set in the game. |
| Priority        | High                                                              |

| ID: FR-55       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 3, 4, 5, 20   | Originator: Susan Yuen (Oct 15, 2018)                          |
| Test Cases      | UT-CS3, UT-CS4, UT-CC1, ST-C3, ST-C7, ST-C8                       |
| Description     | The system shall correctly apply damage to affected characters upon an attack. |
| Rationale       | Damage is an essential component of combat mechanics, and will need to be properly applied to affected characters in order to assume fairness. |
| Fit Criterion   | The system will analyze attacks performed in the game and apply the correct damage done by depleting the health of affected characters in accordance. |
| Priority        | Very High                                                         |

| ID: FR-56       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 8          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-AI10, ST-AI11, ST-AI12                                         |
| Description     | The effect of items shall take place as soon as players use it.   |
| Rationale       | The player will require feedback once they use a resource to gain a sense of value for the item's usage. |
| Fit Criterion   | When an item is selected from the inventory in the hero status window, its predetermined effect occurs immediately. |
| Priority        | Medium                                                            |

| ID: FR-57       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 19          | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | UT-C4, ST-DS3                                                         |
| Description     | The system must display the player's current in-game currency count. |
| Rationale       | Currency allows the player to invest in their future progression. Therefore, it must be visible to the player to aid them in their decision making. |
| Fit Criterion   | The player's currency will always be on-screen during gameplay.   |
| Priority        | High                                                              |

| ID: FR-58       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 19         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-AS6, ST-AS12, ST-DS6                                           |
| Description     | The system must be able to display the health of all characters.  |
| Rationale       | Health is an important part of the win condition, and must be visible to the players at all times to help them assess the current situation and aid them in decision making. The health status of other characters are also integral for assessing the situation. |
| Fit Criterion   | Health status will be visible on-screen at all times during gameplay with combat components, shown above the head of all characters possessing health. |
| Priority        | High                                                              |

| ID: FR-59    | Type: Functional (Primary Gameplay Mode)                          |
|:--------------|:------------------------------------------------------------------|
| PUC: 16, 45        | Originator: Zihao Chen (Oct 12, 2018)                            |
| Test Cases      | ST-W1                                                             |
| Description   | The game shall end with the defender's victory when attackers lose all six lives from their shared life pool. |
| Rationale     | The win condition must be enforced at the end of the game. In this case, the win condition for the defender side is when the attacker side loses a total of six lives from the heroes' shared life pool. |
| Fit Criterion | The attackers will begin with a shared life pool of six lives. The attackers lose a life when one of the hero's health reaches 0, which is subtracted by one from the shared life pool. The game ends and the defender wins when the attackers' shared life pool reaches 0. |
| Priority      | Very High                                                         |

| ID: FR-60      | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 45         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-W2                                                             |
| Description     | The system shall end with the defender's victory if the attackers do not clear the current dungeon floor within the set time limit. |
| Rationale       | The win condition must be enforced at the end of the game. In this case, the win condition for the defender side is when the attacker side cannot complete the main objective and clear the current dungeon floor within the set time limit. |
| Fit Criterion   | The start of a dungeon stage will begin with a set time limit of 5 minutes, which will decrement based on real-world time. If the attackers cannot clear the final objective of reaching the door to the next floor within the set time limit, the game will end with the defender's victory. |
| Priority        | Very High                                                         |

| ID: FR-61       | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 45         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | ST-W3                                                             |
| Description     | The system shall end with the attacker's victory if the attackers successfully clear all stages. |
| Rationale       | The win condition must be enforced at the end of the game. In this case, the win condition for the attacker side is when the attackers successfully clear the main objectives for each stage. |
| Fit Criterion   | When the attackers complete each stage including successfully defeating the final boss at the last stage, the game ends in the attacker's victory. |
| Priority        | Very High                                                         |

| ID: FR-62      | Type: Functional (Primary Gameplay Mode)                          |
|:----------------|:------------------------------------------------------------------|
| PUC: N/A         | Originator: Simon Ma (Oct 18, 2018)                             |
| Description     | The map shall always contain more than 1 path from the entrance |
| Rationale       | This allows Attackers more options regarding the route they can take to reach their goal. |
| Fit Criterion   | When creating maps, the map will be checked to ensure that 2 or more paths exist between the start to finish. |
| Priority        | Medium                                                         |

### Menus and other Systems

| ID: FR-M1       | Type: Functional (Menu)                                           |
|:----------------|:------------------------------------------------------------------|
| PUC: 47, 48, 49 | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M1, ST-M2, ST-M3                                               |
| Description     | The system must display four menu options: Start Game, How to Play, Settings, Quit. |
| Rationale       | The user can easily navigate through the system and request the system to perform the desired action. |
| Fit Criterion   | After the game's initialization, a menu is displayed providing four options to determine the next actions of the system. |
| Priority        | High                                                              |

| ID: FR-M2        | Type: Functional (Menu)                                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 40, 41, 42, 43 | Originator: Susan Yuen (Oct 15, 2018)                         |
| Test Cases      | ST-M7                                                             |
| Description     | The system must display two menu options in the "Start Game" menu: New Match, Join Match upon clicking the "Start Game" button. |
| Rationale       | The user can easily navigate through the system and request the system to perform a desired action. |
| Fit Criterion   | After the game's initialization and when "Start Game" is selected from the first menu, a new menu displays with two options of "New Match" and "Join Match". |
| Priority        | Medium                                                            |

| ID: FR-M3       | Type: Functional (Menu)                   |
|:----------------|:------------------------------------------------------------------|
| PUC: 42         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M9                                                             |
| Description     | The system shall load a new game when the player selects the "New Match" button from the "Start Game" menu. |
| Rationale       | The game needs to transition from its initial start menu to the core gameplay. |
| Fit Criterion   | When the game is initially launched, a menu is displayed. From the "Start Game" menu, when the "New Match" button is selected, the game initializes an instance of a new match. |
| Priority        | Very High                                                         |

| ID: FR-M4       | Type: Functional (Menu)                                           |
|:----------------|:------------------------------------------------------------------|
| PUC: 41, 43     | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M11                                                            |
| Description     | The system must allow the players to join the match via LAN network when the players select the "Join Match" Button. |
| Rationale       | The system should allow users to join a match when desired. This is necessary to allow players to connect to each other to play the game.  |
| Fit Criterion   | When players select the "Join Match" option from the “Start Game” menu, the system will allow them to connect to an existing match with those they are connected to through LAN. |
| Priority        | High                                                              |

| ID: FR-M5       | Type: Functional (Menu)                                           |
|:----------------|:------------------------------------------------------------------|
| PUC: 48         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M5, ST-M15, ST-IGM4                                            |
| Description     | The system shall display the current system configuration setting and options when the player selects the "Settings" button. |
| Rationale       | The player will need to view available configurations in order to customize the game's settings to their individual needs and tastes. |
| Fit Criterion   | When the player accesses the settings options from the main menu or from the in-game menu or hotkey, the system configuration options will open. |
| Priority        | High                                                              |

| ID: FR-M6        | Type: Functional (Menu)                                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 48         | Originator: Susan Yuen (Oct 15, 2018)                             |
| Test Cases      | ST-IGM1, ST-IGM2, ST-IGM3, ST-IGM5, ST-IGM21                      |
| Description     | The settings configuration must be accessible at any time.        |
| Rationale       | The player will need to customize the game's settings to their individual needs at any point during gameplay. |
| Fit Criterion   | The settings menu option will be accessible at all times either on-screen and/or through a hotkey setting that will display the settings configuration menu when selected by the player. |
| Priority        | High                                                              |

| ID: FR-M7        | Type: Functional (Menu)                                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 48         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M16, ST-M17, ST-IGM6, ST-IGM7, ST-IGM8, ST-IGM12, ST-IGM14, ST-IGM15, ST-IGM16, ST-IGM17, ST-IGM18, ST-IGM19 |
| Description     | The system must allow users to change the configuration of the system. |
| Rationale       | The player will need to customize the game's settings to their individual needs and tastes. |
| Fit Criterion   | After the player has accessed and changed the configurations in the settings options, the system will apply the new changes accordingly. |
| Priority        | High                                                              |

| ID: FR-M8        | Type: Functional (Menu)                                          |
|:----------------|:------------------------------------------------------------------|
| PUC: 49         | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M4, ST-M13                                                     |
| Description     | The system shall display a simple tutorial when the player selects the "How to Play" button. |
| Rationale       | The player will need a resource to help them learn the game, thus a tutorial will increase the system's ease of use. |
| Fit Criterion   | After players select the "Help" button from the menu, a tutorial window in the form of a text message with possible images will inform them of the controls and mechanics of the game. |
| Priority        | Medium                                                            |

| ID: FR-M9       | Type: Functional (Menu)                                           |
|:----------------|:------------------------------------------------------------------|
| PUC: 46, 47     | Originator: Zihao Chen (Oct 12, 2018)                             |
| Test Cases      | ST-M6, ST-IGM11                                                   |
| Description     | The system must terminate when the player selects the "Quit" button. |
| Rationale       | The system should allow users to exit when desired. The availability of the option will also help in protecting the integrity of the current game's status and its files. |
| Fit Criterion   | When players select the "Quit" option from the menu, the game will safely exit. |
| Priority        | High                                                              |

| ID: FR-M10      | Type: Functional (Menu)                                           |
|:----------------|:------------------------------------------------------------------|
| PUC: 46, 47     | Originator: Susan Yuen (Nov 16, 2018)                             |
| Test Cases      | ST-M8, ST-M10, ST-M12, ST-M14, ST-IGM9, ST-IGM10, ST-IGM13, ST-IGM20, ST-IGM22 |
| Description     | The system must allow the user to return to the previous menu on any menu screen that is not the main menu. |
| Rationale       | The system should allow users to go back to the previous menu when desired so that they may perform other desired actions that may not be on the current menu screen. |
| Fit Criterion   | When players select the "Back" option from the menu, the game will return to the previous menu screen. |
| Priority        | High                                                              |

<!-- ------------------------------------------------------------------------------------------------------------- -->

## Look and Feel Requirements

### Appearance Requirements
| ID: NFR-1     | Type: Non-Functional (Look and Feel - Appearance)                                             |
|:--------------|:----------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                     |
| Description   | The game model should adopt a realistic high-fantasy world.                                   |
| Rationale     | The game should appear to be high fantasy, but still look like it could realistically exist.  |
| Fit Criterion | The assets used will resemble a realistic high-fantasy world, and will be put together in a way which conveys this style. |
| Priority      | Medium                                                                                        |

### Style Requirements
| ID: NFR-2     | Type: Non-Functional (Look and Feel - Style)                                         |
|:--------------|:-------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                            |
| Description   | The game should have an adventurous exploration feel.                                |
| Rationale     | The game should provide excitement through the suspense of exploration.              |
| Fit Criterion | The game will provide both rewards and punishment depending on the player's actions. |
| Priority      | High                                                                                 |

| ID: NFR-3     | Type: Non-Functional (Look and Feel - Style)                                                      |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: 12, 14, 24, 26   | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The playable characters should not be pre-defined.                                                |
| Rationale     | Players should be allowed to "create" and customize their characters to fit their own play-style. |
| Fit Criterion | After creation, players will have created a "unique" character that suits their style.            |
| Priority      | High                                                                                              |

| ID: NFR-4     | Type: Non-Functional (Look and Feel - Style)                                                      |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The in-game UI should be simple and not screen-space intensive.                                   |
| Rationale     | The game should provide just enough UI to let the player know how to play, and not distract them. |
| Fit Criterion | The game will use generic icons/buttons with affordance and ensure that the size is just large enough to be easily visible and used. |
| Priority      | High                                                                                              |

### Requisite Assets 

#### Audio

| ID: NFR-5     | Type: Non-Functional (Requisite Assets - Audio) |
|:--------------|:------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 15, 2018)       |
| Description   | The game will have at least 4 different soundtracks. |
| Rationale     | There must be at minimum a soundtrack for the menu, pre-phase, dungeon phase, and boss phase. |
| Fit Criterion | A menu theme plays on the menu screen.          |
| Priority      | Low                                             |

| ID: NFR-6     | Type: Non-Functional (Requisite Assets - Audio) |
|:--------------|:------------------------------------------------|
| PUC: N/A      | Originator: Susan Yuen (Nov 5, 2018)            |
| Description   | The game's soundtrack will be grandiose and epic. |
| Rationale     | The soundtrack should incite a sense of adventure to the player, which plays a critical role in the overall player experience that the game is aiming for. |
| Fit Criterion | Select pieces from the "Ultimate Game Music Collection" on the Unity Asset Store which sound grandiose and epic will play when the user plays the game. |
| Priority      | Medium                                          |

| ID: NFR-7     | Type: Non-Functional (Requisite Assets - Audio) |
|:--------------|:------------------------------------------------|
| PUC: N/A      | Originator: Susan Yuen (Nov 5, 2018)            |
| Description   | The game shall have sound effects upon player input and actions. |
| Rationale     | In order to provide feedback to the player on their actions, sound effects shall play. The sound effects should relate to the action performed, and be consistent throughout the game in order to provide proper feedback to the user. |
| Fit Criterion | Select pieces from the "Universal Sound FX" on the Unity Asset Store will play corresponding to the action the player has performed. |
| Priority      | Medium                                          |

#### Visual (Models, Sprites, Menu icons, etc.)

| ID: NFR-8     | Type: Non-Functional (Requisite Assets - Visual) |
|:--------------|:-------------------------------------------------|
| PUC: N/A      | Originators: Susan Yuen, Ethan Chan (Nov 5, 2018) |
| Description   | The game will follow a very stylized and simplistic approach to graphics, settling for low polygon 3D assets used in a 2D way. |
| Rationale     | The game is aiming for a more casual feel. Incorporating low polygon graphics will help achieve this goal by giving the game a simplistic feel. The secondary reason is for performance optimization, as low polygon graphics should render without much graphical latency on lower-end PCs. All character models, enemy models, in-game props, and dungeon environmental pieces should follow this low polygon style to keep the graphics consistent between assets. |
| Fit Criterion | The game is able to run on many computers, each varying in graphics processing ability. The rendered graphics of the game will consist of models from the "POLYGON Dungeons Pack" on the Unity Asset Store, used for the hero models, enemy models, in-game props, and some dungeon environmental decorative pieces. |
| Priority      | Medium                                                |

## Usability and Humanity Requirements

### Ease of Use Requirements

| ID: NFR-9     | Type: Non-Functional (Usability and Humanity - Ease of Use)                                       |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: 1, 11, 13, 25, 39| Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The in-game UI should be quick and easy to use.                                                   |
| Rationale     | In a real-time competitive game, players should be able to quickly execute any desired actions easily. |
| Fit Criterion | Most controls available to both attacker and defender will have a use-depth of 1 or 2 at most. This way, the player will not have to perform more than 1 or 2 actions to execute an in-game action. |
| Priority      | High                                                                                              |

### Personalization Requirements

| ID: NFR-10    | Type: Non-Functional (Usability and Humanity - Personalization)                                   |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: 12, 14    | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | Attackers will be able to customize their character to suit their style of play.               |
| Rationale     | The attackers should be made to feel like they them-self are the ones exploring, therefore created character should represent a persona of them-self. |
| Fit Criterion | Attacking characters will be able to choose different skills before the game starts, as well as customize it further as the game progresses. |
| Priority      | High                                                                                              |

| ID: NFR-11    | Type: Non-Functional (Usability and Humanity - Personalization)                                   |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: 24, 26  | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | The defender will be able to customize their character to suit their play-style.                  |
| Rationale     | The defender should be made to feel like they are the "evil final boss", so their created character should represent that respective persona of them-self. |
| Fit Criterion | The defending player will be able to draft a deck that will change how the defender plays.        |
| Priority      | High                                                                                              |

| ID: NFR-12    | Type: Non-Functional (Usability and Humanity - Personalization)            |
|:--------------|:---------------------------------------------------------------------------|
| PUC: 48       | Originator: Thien Trandinh (Oct 12, 2018)                                  |
| Description   | The player will be able to change video and audio settings.                |
| Rationale     | Players should be able to customize the game settings to their preference. |
| Fit Criterion | The menu settings will allow players to change video and audio settings.   |
| Priority      | Medium                                                                     |

| ID: NFR-13    | Type: Non-Functional (Usability and Humanity - Personalization)                             |
|:--------------|:--------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                   |
| Description   | The system will be able to change video and audio settings.                                 |
| Rationale     | If a player changes the settings, it can be assumed the player would want the same settings the next time they play the game. |
| Fit Criterion | The game will save a default start-up setting state.                                        |
| Priority      | High                                                                                        |

### Learning Requirements

| ID: NFR-14    | Type: Non-Functional (Usability and Humanity - Learning)                                         |
|:--------------|:-------------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                        |
| Description   | The game should be attractive to competitive gamers.                                             |
| Rationale     | In order to have a fun game where players compete against each other, it should be expected that players are willing to learn and improve to win. |
| Fit Criterion | Players will find the game more interesting the more they learn about the game's mechanics.      |
| Priority      | Very High                                                                                        |

### Understandability and Politeness Requirements

| ID: NFR-15    | Type: Non-Functional (Usability and Humanity - Understandability and Politeness)                 |
|:--------------|:-------------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                        |
| Description   | The game and all its mechanics will be understandable through natural intuition or in-game tutorials/hints. |
| Rationale     | Users should not have to rely on external sources to play the game properly.                     |
| Fit Criterion | Users will be able to play the game without an external source of information.                   |
| Priority      | High                                                                                             |

### Accessibility Requirements
| ID: NFR-16    | Type: Non-Functional (Usability and Humanity - Accessibility)                                   |
|:--------------|:------------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                       |
| Description   | The game will be accessible through any PC running supported platforms.                         |
| Rationale     | It can be reasonably assumed that a majority of the target audience will play the game on a PC. |
| Fit Criterion | The game will be distributed through a PC game distributor (like Steam).                        |
| Priority      | Medium                                                                                          |

## Performance Requirements

### Speed and Latency Requirements

| ID: NFR-17    | Type: Non-Functional (Performance - Speed and Latency)                                                 |
|:--------------|:-------------------------------------------------------------------------------------------------------|
| PUC: N/A       | Originator: Thien Trandinh (Oct 12, 2018)                                                              |
| Description   | The game will update in real-time corresponding to the actions of all players.                         |
| Rationale     | To ensure the game is fair, all players must always see the same current state of the game.            |
| Fit Criterion | All players will see the same current state of the game, although not necessarily the same view of it. |
| Priority      | Very High                                                                                              |

| ID: NFR-18    | Type: Non-Functional (Performance - Speed and Latency)                                            |
|:--------------|:--------------------------------------------------------------------------------------------------|
| PUC: N/A       | Originator: Thien Trandinh (Oct 12, 2018)                                                         |
| Description   | Actions performed by players must execute within the game world in real-time instantly.           |
| Rationale     | To be a real-time adventure game, actions in the real world must directly translate to in-game.   |
| Fit Criterion | Actions of characters in-game is based directly on the player's input.                            |
| Priority      | Very High                                                                                         |

| ID: NFR-19    | Type: Non-Functional (Performance - Speed and Latency)                             |
|:--------------|:-----------------------------------------------------------------------------------|
| PUC: N/A       | Originator: Thien Trandinh (Oct 12, 2018)                                          |
| Description   | The current view of each player should be rendered within a quarter of a second.   |
| Rationale     | To avoid latency/discrepancies between what players see, the view that each player sees should be rendered quickly. |
| Fit Criterion | When a player's view is changed, the new view is immediately available.            |
| Priority      | Very High                                                                          |

| ID: NFR-20    | Type: Non-Functional (Performance - Speed and Latency)                                   |
|:--------------|:-----------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                               |
| Test Cases    | ST-C4                                            |
| Description   | Defeated enemies and consumed resources on the map will be removed after 10 seconds.     |
| Rationale     | The game should clear out unnecessary assets to avoid clutter on the players' screen, as well as free in-game resources. |
| Fit Criterion | If a monster is defeated or an item is consumed, it is removed from the playing field.   |
| Priority      | Medium                                                                                   |

### Precision or Accuracy Requirements

| ID: NFR-21    | Type: Non-Functional (Performance - Precision or Accuracy)                               |
|:--------------|:-----------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                |
| Description   | Inputs performed by the user that correspond to an in-game action should accurately and consistently be translated to some in-game action. |
| Rationale     | In order to make the game feel smooth and fair, players should be able to accurately perform actions and witness the expected outcome. |
| Fit Criterion | A player that holds 'W' for 2 seconds will always move the same distance in-game assuming no in-game stat modifier is applied. |
| Priority      | Very High                                                                                |

### Reliability and Availability Requirements

The game does not have any reliability or availability requirements.

### Robustness or Fault Tolerance Requirements

The game does not have any robustness or fault tolerance requirements.

### Capacity Requirements

| ID: NFR-22    | Type: Non-Functional (Performance - Capacity)                                                       |
|:--------------|:----------------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                           |
| Description   | The system should be able to handle 3 attacker characters, the current floor, and a total number of 30 enemies and traps. |
| Rationale     | The system should be expected to handle the greatest possible number of character, NPC, or item spawns.  |
| Fit Criterion | The game renders 3 characters and 30 different objects in the current map without showing noticeable signs of game latency or performance issues. |
| Priority      | High                                                                                                |

### Scalability and Extensibility Requirements

| ID: NFR-23    | Type: Non-Functional (Performance - Scalability and Extensibility)                        |
|:--------------|:------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                 |
| Description   | The game should logically allow for upgrades and new features in the future.              |
| Rationale     | The game is expected to get further upgrades in the future outside of the current scope.  |
| Fit Criterion | The game will be worked on afterwards, outside of the current scope.                      |
| Priority      | High                                                                                      |

### Longevity Requirements

| ID: NFR-24    | Type: Non-Functional (Performance - Longevity)                                    |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | A match of the game must have a play-time of at least fifteen minutes.            |
| Rationale     | The final product must be playable for fifteen minutes for the graded demo.       |
| Fit Criterion | The player will be able to set up their characters or deck, potentially play through 3 floors, and potentially the final boss (assuming attackers don't die and lose prematurely). |
| Priority      | Very High                                                                         |

## Operational and Environmental Requirements

### Release Requirements

| ID: NFR-25    | Type: Non-Functional (Operational - Release)                                      |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The game will run on Windows 7 and up, or Linux desktops with a graphic card of GTX 550 (or equivalent) or higher. |
| Rationale     | This will support the platform of most PC gamers.                                                                                 |
| Fit Criterion | A person boots this game on a windows 8 desktop with a GTX 550 graphics card.                                                                                 |
| Priority      | High                                                                              |

| ID: NFR-26    | Type: Non-Functional (Operational - Release)                                         |
|:--------------|:-------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                            |
| Description   | The user must have a monitor supporting 1280*720 minimum resolution.                 |
| Rationale     | 1280*720 minimum resolution will support the majority of users.                      |
| Fit Criterion | A person with a 1280*720 resolution will be able to easily launch and play the game. |
| Priority      | High                                                                                 |

| ID: NFR-27    | Type: Non-Functional (Operational - Release)                                      |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The user must have some form of audio device for the full experience.             |
| Rationale     | Audio and music is an important aspect of the gameplay experience.               |
| Fit Criterion | A person with speakers or headphones will be able to hear sounds from the game.   |
| Priority      | Medium                                                                            |

### Expected Physical Environment
| ID: NFR-28    | Type: Non-Functional (Environmental - Physical Environment)                                   |
|:--------------|:----------------------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                                     |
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

| ID: NFR-29    | Type: Non-Functional (Security)                                                   |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The game will not allow players to modify any in-game data, attributes, or properties that are not intended to be tampered with. |
| Rationale     | Cheating should be prohibited in a competitive based game.                        |
| Fit Criterion | An experienced player seeing an expected item, enemy, or action should know what the result of it will be. |
| Priority      | Very High                                                                         |

## Cultural Requirements

| ID: NFR-30    | Type: Non-Functional (Cultural)                                                   |
|:--------------|:----------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                         |
| Description   | The product will not purposefully be offensive to any religious or ethnic group.  |
| Rationale     | Being offensive to any racial or religious groups will potentially limit the player base, as well as cause issues with publishing. |
| Fit Criterion | ?                                                                                 |
| Priority      | Very High                                                                         |

## Legal Requirements

### Compliance Requirements

| ID: NFR-31    | Type: Non-Functional (Legal - Compliance)                   |
|:--------------|:------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                   |
| Description   | The game will follow all terms and conditions set by Unity. |
| Rationale     | Unity terms and conditions must be followed.                |
| Fit Criterion | Unity terms and conditions will be followed.                |
| Priority      | Very High                                                   |

| ID: NFR-32    | Type: Non-Functional (Legal - Compliance)            |
|:--------------|:-----------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)            |
| Description   | The game will follow all terms and conditions set out by the course and McMaster University's academic integrity regulations. |
| Rationale     | The course and school's regulation must be followed. |
| Fit Criterion | The rules and regulations will be followed.          |
| Priority      | Very High                                            |

| ID: NFR-33    | Type: Non-Functional (Legal - Compliance)                                       |
|:--------------|:--------------------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                                       |
| Description   | The game will follow all terms and conditions of the Creative Commons License.  |
| Rationale     | The game must follow the rules and regulations of Creative Commons License.     |
| Fit Criterion | The rules and regulations will be followed.                                     |
| Priority      | Very High                                                                       |

### Standards Requirements

| ID: NFR-34    | Type: Non-Functional (Legal - Standards)                           |
|:--------------|:-------------------------------------------------------------------|
| PUC: N/A      | Originator: Thien Trandinh (Oct 12, 2018)                          |
| Description   | The game will follow standards set by Professor Carette.           |
| Rationale     | Professor Carette has expected standards for the finished product. |
| Fit Criterion | The game will follow standards set by Professor Carette.           |
| Priority      | Very High                                                          |

<!-- ------------------------------------------------------------------------------------------------------------- -->
<!-- 5. PROJECT ISSUES @sma7560 -->

## Project Schedule
| Deliverable   | Due Date | Description |
|:--------------|:---------|:----------------------------------------------------------|
| High Concept Doc Rev 0 | Sept 25, 2018 | High level description of game, backstory, and mechanics |
| Sales Pitch Demo       | Oct 2, 2018   | Sales pitch demonstrating gameplay |
| Requirements Doc Rev 0 | Oct 16, 2018  | Document of Requirements |
| First Demo             | Oct 23, 2018  | First demo of the game |
| Implementation Rev 0   | TBD | First implementation of the game |
| Validation & Verification Rev 0   | TBD | Testing for Rev 0 Implementation |
| Concept & Requirements Doc Rev 1  | TBD | Updated High Concept and Requirements Doc for Rev 1 |
| Implementation Rev 1   | TBD | Updated implementation for Rev 1 |
| V & V Rev 1            | TBD | Testing for Rev 1 Implementation |
| Final Demo             | TBD April 2019 | Final demonstration of game in front of judges |

## Risks
Due to the time constraints, the game must be created and assembled in a timely manner at the risk of producing a substandard product which will negatively affect course grades.

## Costs
Though there is no budget requirements put in place by Dr. Carette, the group is in agreement that the cost should not exceed $200 CAD. This project is being developed with Unity Personal Edition, with additional paid and free assets acquired from the Unity Asset Store.

The game is projected to take 7 months time to complete with a hard deadline at the time of the final Demo in April 2019.

## User Documentation and Training

### User Documentation Requirements
Documentation must detail the minimum software and hardware specifications for the game, as well as controls schemes and the tools used in development. Code must also be well documented for future reference.

### Training Requirements
No training is required because common computer hardware is being used.

## Waiting Room
Due to the time constraints, the following features are placed in the waiting room:
* Dynamic/random map generation for replayability
* Single player support
* 1 defender vs. 1-3 attackers support

## Ideas for Solutions
There are no ideas for solutions offered at this time.
