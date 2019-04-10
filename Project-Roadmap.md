Document Overview
------
This document is used to guide other developers in going through the code for our project. Please note that code not intended for final use in the game will be left out of this document.


Design Overview
----
The design of our game's architecture is derived from unity's component based system. The file structure divided into key aspects of our gameplay features and then further divided into scripts managing different mechanics that form those gameplay features. In this way the independent game systems become modular pieces that can be composed together as components in game on different game objects.


Folder Hierarchy : From  *Assets\Scripts* as Root 
------
```
.
├── Animation
├── Artifact
├── Enemy
├── GameManagement
├── Hero
|   ├── Abilities
|   |   ├── Enums
|   |   ├── Projectiles
|   |   └── Skills
|   ├── Basic Attacks
|   └── Heroes
├── Items
├── Network
├── PlayerGeneral
├── Services
└── UI

```

Folder Descriptions
----
| Folder Name | Purpose |
|:---:|----------|
| Animation | Contains the script related to animation controls for the animator on the player.|
| Artifact |  Contains the scripts controlling the capture the flag element of the game. |
| Enemy | Contains the scripts that control enemy behaviour and stats. |
| GameManagement | Game flow management scripts, controlling the prephase and main phase. |
| Hero | Contains all hero related scripts, ranging from abilities to actual stats. |
| Hero/Abilities | Scripts for custom abilities. Contains base data for abilities as well as behaviour management. |
| Hero/Abilities/Enums | Enums for labelling different variables. |
| Hero/Abilities/ProjectileScripts | Unique projectile related behaviours. |
| Hero/Abilities/Skills | Scriptable objects for holding ability data. |
| Hero/Basic Attacks | Basic attack behaviour scripts. |
| Hero/Heroes | Base hero data/information. |
| Items | Scripts related to item behaviour, ie. how they affect the player. |
| Network | Network related scripts, setting up host, connecting to a host as client. |
| PlayerGeneral | Scripts related to general feature controls such as sound and key bindings. |
| Services | Testing related scripts. |
| UI | Scripts for enabling UI functionality |

File Descriptions By Folder Names
----
*Note that all scripts are written in C# and have the .cs extention* 

**Animation** only required the one script to manage the animator state machine. This aspect of the game did not effect gameplay, in terms of mechanics as was left seperate as it is largely independent from the rest of the game's systems.

| Animation | Purpose of Script|
|:---:|----------|
| AnimController | Script for controlling animator state transitions as well as broadcasting them throughout the network. For player avatar only. |

----
<br>

**Artifact** refers to the main objective of the game. The flag for the game's capture the flag game mode. This cornerstone of the game required two main parts. The first, a controller that handles the logic for the actual artifact (Ie. The Ale). The second being an interface for external modules to summon an objective. This was done for modularizing the system.

| Artifact | Purpose of Script|
|:---:|----------|
| ArtifactController | Contains logic regarding the artifact. How it interacts with the players and the game system. |
| ArtifactSpawn | Handle the logic for spawning the artifact on the map/game world. |

----
<br>

**Enemy** refers to the element that adds chaos to the game, the monsters/mobs that are entities in game that are meant to make the game more hectic relative to player versus player interaction as well as the capture the flag objective. The classes used for enemies are meant to model the behaviours as well as the in-game statistics. This was done to create a base enemy skeleton to attach to different prefabs which can then be modified through the inspector.

| Enemy | Purpose of Script|
|:---:|----------|
| EnemyController | Contains all logic regarding enemy AI for movement, player targetting & attacking. |
| EnemyModel | Stats/Data of an enemy. |
---
<br>

**Game Management** classes are a collection of controllers that manage an aspect of the game. The classes are broken down as each individual controller already has enough complexity on its own. This allows for cleaner code that can be reused. It also makes for a more adaptive design that allows for quicker incorporation of feedback to the game flow.

| GameManagement | Purpose of Script|
|:---:|----------|
| AnnouncementManager | Holds functions which instantiate announcements from the server on all player's UI during dungeon play. |
| AudioManager | Controls the audio of the game. |
| DungeonController | Locally updates general dungeon status during dungeon level gameplay. |
| DungeonEnemyManager | Manages all enemies in the dungeon, with regards to spawning enemies. |
| HeroManager | Locally keeps track of all players' hero status and spawn locations. |
| MatchManager | Contains information about the current match's status. |
| PrephaseManager | Includes logic related to the Pre-phase game state. |
| SpawnRoomNoEntry | Blocks all objects from entering the area, except for players. |

----
<br>

**Hero** scripts and classes are related to the many different parts that compose the player character. The classes at the top level encompass more core aspects of the player. Controllers are made for both key parts of what a player is manipulating. The components here are developed so that they can be further expanded upon when new player character features are being developed.

| Hero  | Purpose of Script|
|:---:|----------|
| CharacterMovement| Encapsulates the hero character movement logic. |
| CompassBehaviour | Controls the objective pointer |
| HeroCameraController| Serves as the player's camera during pre-phase and dungeon phase. Camera spawned locally when hero prefab is spawned. |
| HeroController | Contains controls of the player character. |
| HeroModel | Contains all data/state variables regarding the player character. These variables are synced across the network and across all players. |
| HeroSetup | Performs setup upon a new player joining the game. |

----
<br>

**Abilities** are a key aspect of player individuality. As such the classes made for this are designed so that many abilities can be developed quickly as they use the same caster script to parse the skill data as well as manager to hold all the skills. The main idea is structure for more forward thinking development.

| Hero/Abilities  | Purpose of Script|
|:---:|----------|
| AbilityCaster | This script is for casting skills based on their description from the designated Skill Scriptable object Asset. |
| AbilityManager |This script manages the Skill bank as well as equipped skills per player. |
| Skill | A scriptable object script used to describe the base statistics for a skill. |

----

| Hero/Abilities/enums  |Purpose of Script |
|:---:|----------|
| CastType| Enum used to describe how a skill is meant to be cast. |
| CcType| Enum enemy movement imposed by a skill. |
| DamageType | Enum for different types of damage. |
| MovementType | Enum used to describe different movement types that can be done by a player using a skill. |
| SkillType |  Enum used to describe the type of skill, this is used to determine the animation used. |

----

**Projectiles** refer to classes that create unique behaviours for each of the different projectiles. All of them stem of from the BaseProjectile script.

| Hero/Abilities/Projectiles  | Purpose of Script|
|:---:|----------|
| BaseProjectile| This script contains the base behaviour for a projectile based skill/ability. As well as methods to set its parameters. |
| BouncingBolt | This script contains behaviours for the bouncing bolt skill's projectile. |
| DeathBall | This script contains behaviours for the Death Ball skill's projectile. |
| Fireball |  This script contains behaviours for the Fireball skill's projectile. |
| Flamewall | This script contains behaviours for the Flame Wall skill's game object|
| HealingPotion | This script contains behaviours for the Healing Potion skill's game object |
| PiercingShot | This script contains behaviours for the Piercing Shot skill's projectile. |
| StoneWall | This script contains behaviours for the Stone Wall's game object|
| SwordToss| This script contains behaviours for the Sword Toss Skill's projectile.  |

----

**BasicAttacks** scripts define how basic attacks (performed by the player) behave. The are seperated from Projectile skills as damage for basic attack projectiles are calculated differently. Having basic attacks seperate makes it easier to modify the base of basic attack.

| Hero/BasicAttacks   | Purpose of Script|
|:---:|----------|
| BasicAttack | This script handdles the behaviour and logic for a player performing a basic attack. |
| Projectile | This script contains the data and behavioural logic for the projectile launched through a basic attack. |

| Hero/Heroes  | Purpose of Script|
|:---:|----------|
| Hero | This is a scriptable object base describing a hero, mainly for synchronizing the aesthetics of the player across the network. |
| HeroType | This is an enum containing the labels for the different hero types. |

----
<br>

**Items** are the drops that enemies leave behind when killed. Through inheritance 3 seperate items were created to afftect each of the stats. The base class item allows for creation of different items drops.

| Items  | Purpose of Script|
|:---:|----------|
| AttackItem |  Logic for the Attack item drop from monsters. |
| DefenseItem | Logic for the Defense item drop from monsters. |
| HealthItem | Logic for Healing item drop from monsters. |
| Item | Base class for all item drops. |
| MoveSpeedBuff | Logic for the Movement Speed Buff item drop from monsters. |

----
<br>

**Network** scripts control the bulk of the network and how it functions. Aside from the heart of networking it also contains scripts that allow users to interact with the network. As the bulk of it is done through Unity's Network Manager, an extended class was made to add custom functionality.

| Network  |Purpose of Script |
|:---:|----------|
| HostListenerSetUp| Sets up listeners for "New Match" button. |
| JoinListenerSetUp| Sets up the listener for joining the game. |
| NetworkManagerExtension | Extends the default functionality of NetworkManager. |

----
<br>

**Player General** is broken down into miscmiscellaneous classes that control less gameplay related aspects of the game and more ease of life feature of the game. Each class controlling one largely independent system used in game.

|PlayerGeneral|Purpose of Script|
|:---:|----------|
| AudioVolumeController | This script is attached to all volume sliders in the game to allow their functionality. |
| CustomKeyBinding | For storing the custom key bindings set by the user. |
| PlayerSoundController | This script is for controlling which sounds are played for the player when playing the game, pertains mainly to sound effects. |

----
<br>

**Services** contains the scripts related to testing the actual game.

| Services |Purpose of Script|
|:---:|----------|
|IUnityServices|  Interface for accessing Unity services. Needed for performing tests with Unity.|

----
<br>

**UI** classes each manage one part of the UI. This is done as unity allows the UI to be generated and controlled as other game objects would be. This allows each UI element to be worked on independently. This mainly works off of Unity's component based architecture.

|UI|Purpose of Script|
|:---:|----------|
| AudioButton | Behaviour for the audio button to mute/unmute the audio. |
| ControlsSetting | Allows for custom key binding. |
| ErrorPopup | Holds behaviour for error popups. |
| GameOverScreen | Updates elements in the final scoreboard when the match ends, designed off the assumption of 2 players in game at any given moment. |
| InGameMenu | Holds the logic and behaviour for In-game Menu. |
| MainMenu | This script is for Main Menu functionality. |
| PlayerUI | This script holds functionality for the main player interface viewed in game by the player. |
| PrephaseUI | Updates elements in the pre-phase screen. |
| ScoreboardUI | Sets the values in the scoreboard. |
| SkillHoverDescription | Attached to every skill slot to allow for hover descriptions. Also allows for equipping skills by clicking/dragging & dropping during pre-phase. |
| StatWindowUI | Updates UI elements in the stat window. |
| WaitingRoomUI | Updates the UI elements in the Waiting Room. |