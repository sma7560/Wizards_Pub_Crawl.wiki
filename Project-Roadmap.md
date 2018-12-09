Document Overview
------
This document is used to guide other developers in going through the code for our project. Please note that code not intended for final use in the game will be left out of this document.

Folder Hierarchy : From  *Assets\Scripts* as Root 
------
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
└├── Cards

```

Folder Descriptions
----
| Folder Name | Purpose |
|:---:|----------|
| Animation | This folder contains basic script used to test the animation controller created in the unity engine. The code will not be implemented in the final implementation of the game but used as a base. |
| Attacker | This folder contains the relevant folders and files for deriving the controls for the player. The Attacker folder name is from the olde scope of the project and has no inherent meaning as of now. |
| Attacker/Abilities | To contain all relevant scripts pertaining to the skills requirements for the game, such as the pre-phase where the player selects their desired skills for their character as well as what happens when each skill is used as well as other skill statistics. |
| Attacker/Abilities/Enums | Different Enums used in describing skills. |
| Attackers/Abilities/Skills | Using the unity engine's scriptable object framework we are able to quickly produce a multitude of different skills. This folder is used to hold all these made skills. |
| Attacker/Heroes | Holds scripts containing different informatiomn pertaining to the actual playable characters in the game. |
| Combat | Scripts pertaining to combat in the game. The scripts related to the player will probably be removed from here but monster and enemies scripts will continue to be put in here.  |
| Demo | This folder contained scripts related to the art asset demo submission earlier on in semester 1 of the project. Further details on this folder and its files will not be in the scope of this document. |
| Game-Management | General Scripts controlling game phase, flow and general mechanics like damage type. |
| Network | Scripts related to hosting, launching and disconnecting from a game network. This is important to set up for the game to work. |
| Player-General | The Name for this folder is deprecated as it was derived from when there were two types of players. This folder contains scripts pertaining to the player, not their character does. |
| Services | Testing related scripts. |
| UI | Scripts for enabling UI functionality |

File Descriptions By Folder Names
----
*Note that all scripts are written in C# and have the .cs extention* 

| Animation | Purpose of Script|
|:---:|----------|
| Acontroller | Test script for manually testing the animation transitions. |
| RangedSpell | Used only for testing. This script does a basic projectile launch to compliment the animations. |


| Attacker  | Purpose of Script|
|:---:|----------|
| AbilityManager| Used to control which skills are equiped to a hero/character. |
| CharacterMovement| Used for calucation of player velocity. |
| HeroCameraController| Camera Controller for player.|
| HeroController| Character controller for players to interact with game world. |
| HeroSetup | For setting up the character when spawned on the network. |
| Score| For tracking score for the player. |

| Attacker/Abilities  | Purpose of Script|
|:---:|----------|
| AbilityCaster| Script used tooi cast a skill for the player. |
| Skill | Used to describe skills. Utilizes Scriptable object to make skill creation simpler when complete. |

| Attacker/Abilities/enums  |Purpose of Script |
|:---:|----------|
| CastType| Different casting definitions for skills. |
| DamageTime | Time in which damage is applied. (ie. instant, damage over time, etc.) |
| MovementType | Movement incured from the skill. can be used to set things like recoil or damaging teleport skills. |
| Stats | Stats for the player.|

| Attacker/Heroes  | Purpose of Script|
|:---:|----------|
| Hero| Scriptable Object code that allows for the quick definition of additional heroes. Allows for easy addition of content later on. Doubles as a base character sheet contain stats. |
| HeroType | Enum Defining the types of heroes available. |
| NetworkHeroManager | Used to communicate character information to the server. |

| Combat  | Purpose of Script|
|:---:|----------|
| CharacterCombat | Handles basic combat abilities for characters. Currently that is just the basic attack. |
| CharacterStats | Current way of tracking player statistics, this will be moved and overhauled and most likeley will be deleted. |
| EnemyController | Basic AI for controlling Minion Spawns.|
| EnemyStats | Will be deprecated. Original intention was to store enemy stats and behaviour types. Will be implemented in the future as a scriptable object. |
| Stat | For storing character values in a isolated and modular way.|

| Combat  | Purpose of Script|
|:---:|----------|
| CharacterCombat | Handles basic combat abilities for characters. Currently that is just the basic attack. |

| Game-Management  | Purpose of Script|
|:---:|----------|
| DamageType | The differentdamage type used in game stored as an enum for use in other scripts. |
| DungeonController | Used to control the dungeon status during play.|
|DungeonEnemyStatem |keeps track of spawn locations|
|HeroState | Keeps track of hero status|
| Interactable | Base script to inherit from for other object to use. |
|objectiveController | This script is for controlling delegation of relics. |

| Network  |Purpose of Script |
|:---:|----------|
| DisconnectListenerSetup | This script adds a listener to the UI for disconnecting from the server. |
| HostListenerSetUp| Adds listener for creating a host in game.|
| JoinListenerSetUp| Adds listener for joining games. |
| NetworkGameController | Intended to keep track of game state on the server. |
| NetworkManagerExtension | An extension of the Unity provided NetworkManager with some custom functions to set up UI. |

|Player-General|Purpose of Script|
|:---:|----------|
| ArtifactController | With the redo of scope, this pertains to the new objective to collect artifacts.|

| Services |Purpose of Script|
|:---:|----------|
|IUnityServices|  Interface for accessing Unity services. Needed for performing tests with Unity.|

|UI|Purpose of Script|
|:---:|----------|
|InGameMenuController| Controlling listeners in the Menu. |
| MainMenu| Used for implementing some menu functionality through code rather than through the unity editor interface.|