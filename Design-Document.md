**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

<!------------------------------ 1. Overview ------------------------------->

## Design Overview
The final game will be a local area network based game and will be built on Unity as per project specifications. As Unity will be used, a component based architecture will be used as it is how Unity is designed to work. This will allow the reusability of code in the form of components in the game engine which will save on costs in the form of time. The organization of the components is based on its functionality with respect to the game as a whole. Having the game designed in this way keeps the hierarchy organized and modular.

### System Characteristics
The characteristics of the system which we aim to achieve include the following:
- highly responsive and accurate in representing its current state to the users.
- customizable in play style for each individual user.
- simple but intuitive interface.
- able to support 2 players, with scalability to support more in the future.
- Easily maintainable for the future.
- secure to prevent unwanted modification of data in the game.

<!------------------------------ 2. Folder Hierarchy ------------------------------->

## Folder Hierarchy  

From  *Assets\Scripts* as Root:

```
.
├── Animation
├── Attacker
|   ├── Abilities
|   |   ├── Enums
|   |   └── Skills
|   └── Heroes
├── Combat
├── Demo
├── Game-Management
├── Network
├── Player-General
├── Services
└── UI

No Longer in Use (From Old Scope)
├── Defender
└── Cards
```

<!------------------------------ 3. Component Description ------------------------------->

## Component Description

| ID: Animation | Files: AnimationController.cs, TestAnimController.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Allows for interfacing with animators within the engine from other components and abilities. |
| Function | Handle state machine transitions for other components that require animations to be played. |
| Subordinates | -- |
| Dependencies | For this component to be utilized a animator must be created and assigned to the script. As it activates certain parts of the state machine for the animator, managing the transitions.|
| Interfaces | -- |
| References | -- |
| Processing | -- |
| Data | -- |

| ID: Skills | Files: CastType.cs, CcType.cs, DamageTime.cs, MovementType.cs, SkillType.cs, Stats.cs, BaseProjectile.cs, AbilityCaster.cs, Skill.cs, AbilityManager.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Allows for creation of and utililzation of abilities for players.  |
| Function | This component creates a set of tools for the developers to create abilities as well as making them usable by the system to bring into play for the player. |
| Enum | Stats, SkillType, MovementType, DamageTime, CcType, CastType |
| Data | Data contained in a skill includes the skill name, description, icon, cooldown, skill type (enum), cast type (enum), range, damage type (enum), damage amount, projectile model, projectile speed, CC type (enum), movement type (enum), movement distance, and particle effects. |

| ID: Heroes | Files: Hero.cs, HeroType.cs, NetworkHeroManager.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Holds information and functionality with regards to requirements set out for the player characters, dubbed "Heroes". |
| Function | This component creates a set of tools for the developers to create heroes as well as holding the stats for the characters to interact with the system implemented. |
| Dependencies | This component is dependent on the Network component as it is required to synchronize data across the network of players.  |
| Interfaces | Inherits NetworkBehaviour.cs via NetworkHeroManager.cs, therefore interfacing with the Network component. |
| Enum | HeroType |
| Data | Statistics of the character and its hero model. |

| ID: Combat | Files: CharacterCombat.cs, DamageType.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Holds functionality of the main gameplay interaction between player vs player, and player vs AI. |
| Function | This component holds the functions that lets players perform combat such as attacking, as well as that of enemies attacking back. The damage and health of each participating entity in the combat interaction is calculated based on their stats. |
| Subordinates | Stats (Heroes and Enemy) |
| Dependencies | Combat relies on character stats of each participating entity in order to calculate the damage they should take. Combat also relies on Network to synchronize the data across all players. |
| Interfaces | Inherits NetworkBehaviour.cs via CharacterCombat.cs, therefore interfacing with the Network component. |
| Processing | The damage dealt by an attack is calculated based on the statistics of the participating entities, the distance between the two entities (whether or not they are within attacking radius), and the attack cooldown to prevent players from spamming attacks. |
| Data | Location of players and enemies. |

| ID: Enemies | Files: DungeonEnemyManager.cs, EnemyController.cs, EnemyStats.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Handles enemies, and everything related to their direct usage. |
| Function | This component handles the spawning of enemies, as well as statistics, characteristics, and behaviour/interaction in-game. |
| Subordinates | Combat, Services |
| Dependencies | UnityService is required to instantiate enemies when they are spawned, and to destroy the enemy object once it is defeated. The location of the enemy must also be synced on the network to be consistent across all players. |
| Interfaces | Inherits NetworkBehaviour.cs via all enemy scripts, therefore interfacing with the Network component. |
| Processing | The distance between enemies and its closest player is calculated for enemy targetting AI to function. This is done by looping through the 'Player' tag and calculating the distance between each, then finding the shortest distance. If this distance in within the targetting radius of the enemy, the enemy will face and follow that player. As for enemy spawn locations, random spawn locations are picked from a pool of possible spawns. |
| Data | Data stored include enemy stats, target radius, and possible spawn locations, enemy and player locations, and the current number of active enemies in the dungeon. |

| ID: Network | Files: DisconnectListenerSetup.cs, HostListenerSetup.cs, JoinListenerSetup.cs, NetworkManagerExtension.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Holds communication between two player clients. |
| Function | Manages all network related settings and connections via Unity's networking pipeline. This includes synchronizing player states and data. It updates MatchManager with any new connections, and initializes Prephase upon a new match. |
| Subordinates | MatchManager, Prephase |
| Dependencies | UnityEngine.Networking |
| Processing | Many of the in-game components utilize Unity's built-in network components to synchronize with the NetworkManagerExtension.cs script. |

| ID: Score | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Services | Files: IUnityService.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Interface for accessing third-party libraries to allow dependency injection during unit testing. |
| Function | Currently, we have one service class for accessing Unity services. This service class acts as a layer between Unity services (UnityEngine) and the rest of the game code, which was needed to separate Unity's functions from our game code logic. Isolating Unity services (UnityEngine) allows us to perform dependency injection during unit testing, as we can mock the service interface class using NSubstitute rather than relying on actual input through Unity's functions. Examples of such functions the service layer intercepts are Input.GetAxisRaw(), Input.GetKeyDown(), Input.mousePosition, Time.deltaTime, and etc. |
| Dependencies | UnityEngine |
| Interfaces | IUnityService |

| ID: Menu & UI | Files: StatWindowUI.cs, SkillHoverDescription.cs, PrephaseUI.cs, PlayerUIController.cs, MainMenuController.cs, InGameMenuController.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Allows players to navigate options and see the current game status in order to interact with the game. |
| Function | The menu displays the list of current actions the user may take, and allows them to perform these actions by clicking on the listed options. The UI displays the current game status to the user, allowing them to understand the current status and make decisions in the game based off this information. As such, classes dealing with Menu and UI interact directly with the graphical elements of the game. Examples of what is handled in this module include the UI for the in-game stat window (can be opened by pressing the key K during a match), the UI for the list of skills displayed during pre-phrase, the pre-phase menu and UI, the player UI during a match (displaying health, match timer, and skills with cooldowns), the in-game menu (can be opened by pressing ESC while in game), and the main menu. |
| Subordinates | Heroes, Skills, Prephase, MatchManager |
| Dependencies | External dependencies include UnityEngine, TMPro (for displaying text), and System.Math (for parsing match time left to display in player UI). Heroes are required to get hero stats for display on player and stat window UI, Skills are required for display in pre-phase and player UI, Prephase is required for pre-phase UI, and MatchManager is required for match time left which is displayed on player UI. |
| Data | Holds data of text displayed in the game. |

| ID: Prephase | Files: PrephaseManager.cs PrephaseUI.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | All logic regarding the pre-phase of the game is handled in this component. |
| Function | Logic related to the pre-phase is handled in this component, which include logic such as the current state of the pre-phase (waiting for players, room full, and not active), decrementing the pre-phase timer once the room is full, updating other components with changes made during the pre-phase (ie. notifying Skills component of currently equipped skills, notifying Heroes component of changes in attributes and currently selected hero, etc.), and starting the match once the pre-phase timer reaches 0. |
| Subordinates | Skills, Heroes, MatchManager |
| Dependencies | Prephase is dependent on MatchManager in order to get the current number of players connected, which is important for setting the current pre-phase state to "RoomFull". It is also dependent on networking to sync all data updated by players during pre-phase to all other players in the match, as well as having a consistent pre-phase timer across all players. Prephase is also dependent on Heroes in order to display the hero models and updates its stats, as well as Skills in order to have a skill bank to display and to update equipped skills. |
| Interfaces | Inherits NetworkBehaviour.cs via PrephaseManager.cs, therefore interfacing with the Network component. |
| Enum | PrephaseState (WaitingForPlayers, RoomFull, NotActive) |
| Data | Default heroes (king, wizard, rogue), currently selected hero, attribute values and attribute points left, pre-phase time limit, and current pre-phase state (based on PrephaseState enum). |

| ID: MatchManager | Files: MatchManager.cs, GameEndController.cs, DungeonController.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Controls the overall game flow and contains information about the game's current status. |
| Function | Provides the overlaying structure for the game, tracking connected players, keeping a match timer, handling the end of a match, audio, and functionality for accessing in-game menu and hero stat window.  |
| Subordinates | Prephase, Menu & UI, Services |
| Dependencies | Closely relies on networking to store all player connections in order to determine the number of players in the match. Relies on Menu & UI and Services in order to access the in-game menu and hero stat window by calling Services to detect key input. Also relies on Prephase in order to check its status to determine whether the menus can be opened or not. |
| Interfaces | Inherits NetworkBehaviour.cs via MatchManager.cs, therefore interfacing with the Network component. |
| Data | Holds data on the number of connections (number of players in the match), IDs of each player (based on connection ID), time left in the match, win condition data and soundtracks. |

| ID: Artifacts | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Objectives | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Camera | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

<!------------------------------ 4. Component Interaction ------------------------------->

## Component Interaction Diagram
(optional) Make a diagram specifying how components interact with each other.

<!------------------------------ 4. Component Breakdown ------------------------------->

## Component Breakdown
<!-- Use this section if you feel like you need add more detail -->

| Component ID | (enter component ID here) |
|-----------------|:----------------------------------------------------------|
| Design Decision | (name the design decision/specific thing to be discussed) |
| Files | (name the files that hold the code in question) |
| Explanation | (explain here) |

<!------------------------------ 5. Traceability Matrix ------------------------------->

## Functional Requirements Traceability Matrix

<!-- Make sure every single Requirement ID is filled, with the corresponding component ID(s) that fulfill it -->

| Requirement ID | Component ID |
|----------------|--------------|
|  |  |