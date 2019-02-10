**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

<!------------------------------ 1. Overview ------------------------------->

## Design Overview
The final game will be a local area network based game and will be built on Unity as per project specifications. As Unity will be used, a component based architecture will be used as it is how Unity is designed to work. This will allow the reusability of code in the form of components in the game engine which will save on costs in the form of time. The organization of the components is based on its functionality with respect to the game as a whole. Having the game designed in this way keeps the hierarchy organized and modular.

### System Characteristics
List the characteristics of the system. Examples of characteristics include:
- to operate in real-time or in bursts, linked to month-end reporting
- the nature of the interface to the users of the system
- a large number of concurrent users
- to be highly resilient or fault tolerant
- to provide security features to protect data
- to be scaleable and easily maintainable in the future
- to have any special back-up facilities to protect important data.

### System Architecture
This section should describe the general architecture of the system (ie. how the networking stuff works).

<!------------------------------ 2. Folder Hierarchy ------------------------------->
## Folder Hierarchy  
------
From  *Assets\Scripts* as Root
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

| ID: Abilities | Files: CastType.cs, CcType.cs, DamageTime.cs, MovementType.cs, SkillType.cs, Stats.cs, BaseProjectile.cs, AbilityCaster.cs, Skill.cs, AbilityManager.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Allows for creation of and utililzation of abilities for players.  |
| Function | This component creates a set of tools for the developers to create abilities as well as making them usable by the system to bring into play for the player. |
| Subordinates | -- |
| Dependencies | UI/Menu Component is dependent on this component to display data relevant to the skills, such as cooldown time and skill descriptions. |
| Interfaces | -- |
| References | -- |
| Processing | -- |
| Data | This component holds all description data referencing the abilities created. |

| ID: Heroes | Files: Hero.cs, HeroType.cs, NetworkHeroManager.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Hold information and functions with regards to requirements set out for the player characters, dubbed "Heroes". |
| Function | This component creates a set of tools for the developers to create heroes as well as holding the stats for the characters to interact with the system implemented. |
| Subordinates | -- |
| Dependencies | This component is dependent on the Network component as it is required to synchronize data across the network of players.  |
| Interfaces | Interfaces with the Network Component via the NetworkHeroManager.cs script. This script falls under both Heroes and Network components. |
| References | -- |
| Processing | -- |
| Data | Character Statistics |

| ID: Combat | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Monsters | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Network | Files: NetworkHeroManager.cs, DisconnectListenerSetup.cs, HostListenerSetup.cs, JoinListenerSetup.cs, NetworkManagerExtension.cs |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Hold communication between two player clients. |
| Function | Manage all network related settings and connections via Unity's networking pipeline. This includes synchronizing player states and data. |
| Subordinates | -- |
| Dependencies | Heroes |
| Interfaces | Heroes: Through NetworkHeroManager.cs hero stats are synchronized throughout all peers on the game's network.  |
| References | -- |
| Processing | Many of the in game components utilize Unity's built in network components to synchronize with the NetworkManagerExtension.cs script. |
| Data | Player States, Character Statistics |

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

| ID: Services | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Menu & UI | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Prephase | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Match Manager | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

| ID: Dungeon Controller | Files: (list the all filenames under this component) |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Purpose | Purpose should be defined by tracing it to the software requirements that it implements. |
| Function | Short description of what the component does. |
| Subordinates | This section should list the modules that are 'called by' this component. |
| Dependencies | The dependencies of a component should be defined by listing the constraints placed upon its use by other components; i.e. what operations have to have taken place before this component is called? What components have to be executed after this one? |
| Interfaces | Interface description should be defined if this component interfaces to other components in the same system. |
| References | Explicit references should be inserted where a component description uses or implies material from another document. |
| Processing | Any specific algorithms to be used should be stated or referenced. |
| Data | Data that the component may hold. |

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