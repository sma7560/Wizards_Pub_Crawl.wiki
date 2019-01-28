**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

<!------------------------------ 1. Issue Breakdown ------------------------------->

## Legend
### Priority
Priority is organized into 4 categories:
1. **P0 - urgent priority**; allocated to issues that are game breaking and must be fixed ASAP.
2. **P1 - high priority**; allocated to issues which have been deemed important and need work.
3. **P2 - medium priority**
4. **P3 - low priority**; allocated to issues which will be worked on once all important issues are set aside.


<!------------------------------ 2. Issue Breakdown ------------------------------->

## Issue Breakdown

### Menu & UI

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|---------------------------------------|:---------------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|----------------|
| Add error messages. | 113, 161 | Currently, if users perform invalid actions (such as joining a game without entering a valid IP address), there is no feedback at all from the game. This can leave users in confusion on what the current state of the game is and why their action resulted in no feedback. Therefore, adding error messages would remove this confusion. | P2 | March 30, 2019 |
| Add instructions or a tutorial. | 163 | Currently, a lot of game mechanics and controls have no description, leading to a lot of confusion on how the game operates and how to play. Therefore, adding a tutorial or instruction section could remedy a lot of the confusion regarding how to play the game and how the game works. | P2 | March 30, 2019 |
| Add more options to the options menu. | 169 | User thinks that the options menu looks barren with only the volume option. More options such as master volume, volume for sfx, volume of music, and etc. were planned for future implementation, which would make the options menu seem less barren. | P3 | March 30, 2019 |
| Add more content to the main menu. | 182 | User thinks that the main menu looks too simplistic, and that adding graphics would look better. This has already been planned, and we are looking to add footage of the dungeon to replace the current colour background. | P2 | March 30, 2019 |
| Join match button looks like a title. | 183 | Due to the placement of the "Join Match" button, user thought that it was a title. Moving the button below the IP address field can make it seem more like a button rather than a title. | P3 | March 30, 2019 |
| Some UI elements are hard to see. | 175 | Particularly, Q and E elements on player UI is hard to see on a black background. A change in the colouring (such as an outline on the text) would fix this issue. | P3 | March 30, 2019 |
| Game Options not persisting | 105 | Volume option does not persist after loading screens. | P3 | March 30, 2019 |
| Correct Spelling in menus | 127, Misc | line on the text) would fix this issue. | P3 | March 30, 2019 |
| Volume slider cannot be dragged fully. | 55 | User is unable to drag volume slider all the way to the right or left. This can be fixed with scaling UI. | P3 | March 30, 2019 |
| Player's action is enabled in pre-phase | 74 | Creating new state for the characterts in pre-phase would fix this issue. | P3 | March 30, 2019 |
| The remaining attributes point can't be revealed unless starting to assign attribute | 93|We will rework the pre-phase to solve the issues| P3 | February 29, 2019 |
| No instruction in "How to play"| 95, 154 | We will implement instructions in next version| P2 | February 29, 2019 |
| When a new game starts, some texts on the left side are blocked. | 147 | Submitter did not attach any images, so it is unclear at what stage this occurs and with what text. Commented asking for images. | ? | March 30, 2019 |
| Network settings menu option doesn't do anything. | 151, 158 | This menu will be removed. | P3 | March 30, 2019 |
| There is an in-game graphics menu that doesn't do anything as it only offers one resolution and one preset (High). | 157 | We will likely remove the in-game graphics menu. | P3 | March 30, 2019 |
| UI has incorrect spelling/labelling | 127, 159 | We will alter the text to correctly display, fixing spelling errors and displayed text. | P2 | February 28, 2019 |
| Display the maximum number of players allowed during a match. | 160 | We will add that to the UI. | P2 | February 28, 2019 |

### Map

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|----------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| The dungeon map has holes. | 106, 164 | A revamp of the map and prefabs used in the map could resolve issues with empty spaces between tiles. | P2 | February 28, 2019 |
| Monsters can move through walls. | 171 | Need to look into how the map is baked (for navmesh agent of how monsters navigate) and fix issues with walls. A revamp of the map will resolve this issue. | P1 | February 28, 2019 |
| Able to walk through some walls. | 181 | Some of the walls do not have a collider, which will need to be fixed during map revamp. | P1 | February 28, 2019 |
| Walls can be clipped through. | 49 | Players can sometimes clip through walls, and become unable to return to the actual map. Adding double face walls, or switching to 3D models would solve this. | P1 | Deadline |
| Attacks go through walls | 66 | Attacks from characters go through walls. Adding rigid body to these projectiles should solve problem. | P1 | February 28, 2019 |
| Artifact does not properly interact with map. | 72, 53, 98 | The artifact when dropped is embedded into the ground. Sometimes, it falls through completely. Potential fix is to have the artifact spawn a bit above ground, and have it "fall" down using gravity. | P1 | February 28th, 2019 |
| Part of the map cannot be walked on.| 84, 92, 97|Some texture of the walls are off, so there is actually a wall so it can't be walked on.  Will rework the wall's texture.| P2 | February 29, 2019 |
| Change map's visual textures to make for a more unique environment.| 110, 119, 120 | One of the few issues for the map that won't be focused on as it has no real impact on gameplay and is more of a nice to have. | P3 | March 29, 2019 |

### Networking

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|------------------------------------------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Rotation of player not shown correctly on other player's screen. | 180, 61 | The rotation of other players is not shown correctly due to networking issues, which need to be resolved as soon as possible. | P0 | February 28, 2019 |
| Display for number of characters connected incorrect for player 1 | 60 | The display for number of characters connected is never updated after initiliazed. Add an update function for UI whenever new player joins | P2 | March 30, 2019 |
| Scoreboard is shown way too late after the match ended | 82, 100|We will set a new timer for the scoreboard.| P3 | February 29, 2019 |
| The menu function after game ended doesn't work on guest's game. | 87|This is a network bug, further investigation is necessary| P2 | February 29, 2019 |
| Error handling on occupied IP | 107 | When running the game twice on the same computer, using the same IP for LAN causes the game to break as there is no proper error handling. | P0 | February 29, 2019 |
| LAN Lobby Listing | 118 | Suggestion that might be implemented if there is time but it allows for easier connection/networking use for the player. | P3 | March 29, 2019 |

### Game Objectives

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|----------------------------|-----------------|-----------------------------------------------------------------------------------------------|----------------|---------------|
| Objectives status not updated | 67, 135 | Objectives status does not update. This will be implemented soon. | P1 | February 28, 2019 |
| Provide players information on in game events such as the objective being claimed, etc. | 114 | Gives players more information to make decisions in game. | P1 | February 28, 2019 |

### Skills

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|---------------------------------|:---------------:|------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Can shoot skills through walls. | 174 | Revamp of a map could solve issues with colliders that may have resulted in skills shooting through walls. | P1 | February 28, 2019 |
| Add more skills. | 177 | This is already planned. | P1 | February 28, 2019 |
| Bouncing bolt path inconsistent. | 187 | The path of bouncing bolt is not predictable to users, which need to be resolved. | P3 | March 30, 2019 |
| Skill shot does not follow direction of mouse when moving. | 64 | Users find it more intuitive for skills to aim in direction of mouse. Skill shot aiming via mouse will be added. | P3 | March 30, 2019 |
| Bouncing bolt appears to bounce before hitting a wall. | 145 | We will look into this, it could be related to the camera angle and/or the colliders. | P2 | February 28, 2019 |

### Player Controls

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|----------------------------|-----------------|-----------------------------------------------------------------------------------------------|----------------|---------------|
| Description of the problem | Links to issues | Determine (and document) why that feedback was given and what is the real "problem" behind it | P0, P1, P2, P3 | Deadline date |
| Inconsistent moving speed | 75, 96, 138 | Need to rework animation and movement script to fix this issue. | P2 | February 29, 2019 |
| Press Enter key to join game | 132 | Menus with integrated keyboard controls are currently a low priority. | P3 | March 30, 2019 |
| Issues adding/subtracting during stat allocation for Player 2. | 133 | We are considering revamping or removing stat allocation altogether. | P1 | February 28, 2019 |
| Add numpad controls for spellcasting. | 137 | Key remapping support is low priority for us at the moment. | P3 | March 30, 2019 |
| Add mouse-click to attack as an option. | 138 | We could offer different control schemes with or without the mouse, but this is low priority. | P3 | March 30, 2019 |
| Revamp camera controls; add zooming to camera | 139, 142 | We plan to fine tune the camera as we continue development. We are also considering switching to a third-person perspective. | P2 | February 28, 2019 |
| Add click-and-drag to rearrange skills | 140 | Skills can already be rearranged by unequipping and reequipping as necessary. While this would streamline the process, it is a low priority. | P3 | March 30, 2019 |
| Character model does not face the direction of movement. | 148 | Can be fixed by coding the model to rotate in sync with its movement direction, or by switching to a third-person perspective. | P3 | March 30, 2019 |
| E button in corner does not do anything. | 155 | E was originally reserved for a currently unimplemented item system. We are deciding whether to keep or drop the system. | P2 | February 28, 2019 |
| Mouse Controls Locking up | 125 | In seperate instances when the actions to try and recreate this issue were performed the issue did not present itself. This control locking is currently under investigation. | P2 | February 28, 2019 |
| Diagonal movement is faster than simple vertical/horizontal movement | 126 | This is caused by some internal logic for movement that needs to be altered. | P2 | February 28, 2019 |

### Stats

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|--------------------------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Stat allocation for Player 2 is initially all 0. | 133, 176 | Initially, the stats for Player 2 is set to all 0, which is incorrect. This code logic needs to be resolved. | P1 | February 28, 2019 |
| Performing stat allocation on Player 2 does not behave as expected. | 133, 185 | There is currently a glitch with stat allocation on Player 2 (ie. incrementing/decrementing stats does not correspond to the correct stat being manipulated). This glitch will be looked into and resolved. | P1 | February 28, 2019 |
| Players can't score through killing minions | 80|Minion script need to be reorked to fix the issue.| P2 | February 29, 2019 |
| Explain each stat more | 111 | Player stats need more explanation on how they effect the player. This will be altered when moving on with the reconfiguration of stat system for the player side. | P3 | March 29, 2019 |

### Spawning and Death

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|--------------------------------------|:---------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Can enter walk animation while dead. | 144, 170 | Currently, the game simply rotates the model 90 degrees upon death and stops the model from moving. However, animation of walking is still possible. This needs to be resolved by using state machine in animations. | P2 | February 28, 2019 |
| Character cannot respawn due to spawn being stuck | 47 | Monsters can follow character to spawn, and stand over the location where characters respawn, preventing them from respawning. This will be fixed by making spawn points a "safe zone" | P1 | February 28, 2019 |
| Enemies do not change aggro after killing a player | 48 | Enemies do not find a different target for aggro after succesfully killing a player. This can be fixed, by telling the monster algorithm to look for a new object with tag "player" after it's current object with tag "player" is changed to "dead". | P1 | February 28, 2019 |
| Player health can go under 0 | 62 | Player's health can continue going down after hitting 0. Add function to check if HP is above 0 before decrementing. | P2 | March 30, 2019 | 
| Game continues after game over | 69 | User noticed that they could still move and attack, and enemies would still do the same after game over. A function to "pause" the game on game over will be added. | P2 | March 30, 2019 |
| Incorrect character was spawned | 78|This is a rare bug, further investigation is necessary| P2 | February 29, 2019 |

### Combat

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|----------------------------|-----------------|-----------------------------------------------------------------------------------------------|----------------|---------------|
| Attribute allocation doesn't work. | 46, 58, 59 | Users complained that stat allocation did not work. Stats will be implemented into game soon. | P1 | February 28, 2019 |
| Player's health sometimes not affected by minions | 74 | Minion's script need to be reorked so it moved on to next target| P1 | February 28, 2019 |
| Spell direction is not correct at the first time | 83 | We will rework the animation to fix the issue| P2 | February 29, 2019 |
| Minions will decrease player’s health even he/she’s dead | 94 | Will rework minion script so it go after a new target | P3 | February 29, 2019 |
| Players can move, attack, and cast all at the same time | 143 | We plan to rework it so that players cannot attack and cast simultaneously. | P2 | February 28, 2019 |

### Balancing

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|-----------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|----------------|
| Pre-phase too short for Player 2. | 162 | User feels that Player 2 does not have enough time during pre-phase. Extending pre-phase and not allowing Player 1 to enter pre-phase before Player 2 could make the game more fair. | P3 | March 30, 2019 |
| Balance skill cooldowns. | 177 | User feels that the cooldowns are not balanced. Balancing of combat will be done after all combat issues are resolved. | P2 | March 30, 2019 |
| Hitboxes too large. | 186 | Balancing related to combat (such as hit boxes) will be done after combat is completed. Currently, the cube monsters in place are only placeholders and not the final monsters that will be implemented. Creation of the final monsters will take balancing of hit boxes into more consideration. | P3 | March 30, 2019 |
| Melee attacks are too weak. | 45 | User finds that melee attacks are too weak compared to monster's melee attacks. | P2 | March 30, 2019 |
| Deathball too slow. | 51 | User says the deathball skill is too slow, and makes navigating your character after casting it troublesome | p3 | March 30, 2019 |
| Different classes do not have different attributes. | 54 | Users say picking different classes has no difference in stat. This will be implemented soon. | P2 | February 28, 2019 |
| Deathball kills its caster too easily. | 134 | Potential fixes include immobilizing the player while casting, or removing self damage altogether. | P2 | February 28, 2019 |

### Invalid Issues

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|----------------------------------------|:---------------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|----------|
| Blurry character model while moving. | 165 | User finds that the King character is blurry while walking south. This issue could not be reproduced, and is thus deemed as a non-issue. | None | N/A |
| Multiple models of the same character. | 166 | User states that facing south-west and moving up and down results in two character models imposed on each other. This issue could not be reproduced, and thus is deemed as a non-issue. | None | N/A |
| No Mac build. | 168 | User could not run the game due to them owning a Mac. The game was not planned to support Mac in the requirements as none of the developers own a Mac to test the game on. The possibility of Mac support could be possible in the far future. | None | N/A |
| Add friendly fire among players. | 173 | This is intentional as this is a competitive game where players fight each other. Adding instructions or a tutorial describing the game objectives and mechanics would solve this confusion. A tutorial is already planned. | None | N/A |
| Artifact disappears after dying. | 178 | There is not much description in this issue. Not sure if the issuer meant when the player is holding the artifact and dies, or dies without picking up the artifact. If the issuer meant that the artifact disappears after player dies when the player is holding it, this is intentional. The player is supposed to pick up the artifact and return to their spawn point without dying. Adding instructions or a tutorial would resolve this confusion. | None | N/A |
| Add controller support. | 179 | Controller support is not in the requirements of the game. Support could be possible in the far future. | None | N/A |
| Can destroy other skills with skills. | 156, 172 | This was intentional to add another layer of depth to combat. | None | N/A |
| Character clipping during movement. | 184 | User finds that King character clips during movement. More information is needed (ie. screenshot) to understand what the user means. | None | N/A |
| Charaacter dies when colliding with wall. | 50 | User claims to have died when walking into a wall. Was not able to replicate. More information needed. | None | N/A |
| Characters not able/ able to walk past/not able to walk past terrain. | 65, 71 | User is unable to walk over quarter circle floor tile between perpendicular walls, and able to walk through thrones. These map design and corresponding obstacles are intentional. | None | N/A |
| Assign ability to different keys | 70 | User suggested we change key bindings. We're content with our key bindings. | None | N/A |
| Player 2 was able to join player 1's game, but not vice versa. | 73 | User says player 1 cannot join player 1's game. This is intended, as player 1 is host, and player 2 client. |
| Graphics settings not included in menu settings. | 57 | User says there is no graphics settings in menu, but there is one in-game. All graphics settings option will be removed completely. | None | N/A |
| If player has an artifact, it is not visible to other player. | 68 | User  expected to know when other player has artifact. We don't believe it is necessary to tell other player that information. | None | N/A |
| Number of character shows maximum of 2 | 77, 79|Right now the game is desinged for maximum 2 players.| None | N/A |
| If the cast is spell right when the player’s health hits 0, the spell still comes out. | 91| Described issues was intended in the game design.| None |N/A |
| Give each Character type different weapons. | 136 | We have no plans to give the models different weapon models |
| Pressing opposing directional movement keys result in no movement. | 141 | This is working as intended. |
| Highlight position of other teammates. | 146 | This is currently a 1v1 competitive game. Submitter likely misinterpreted the game's objectives, but we will have a comprehensive How to Play section that should clear up confusion |
| Add indicator of player lives remaining. | 149 | Currently players have infinite lives, scoring and points are mainly based off of capturing artifacts and completing side objectives. |
| Player attacks fire in direction of movement. | 150 | Our current control scheme allows players to aim in any direction with the mouse even when moving. |
| Player takes damage when game is paused. | 152 | This is a multiplayer game with no pause functionality present, this is working as intended. |
| Characters should each have different appearances. | 153 | We do not plan to add skins for the different character classes. |

<!------------------------------ 3. Strategy for Issue Resolution ------------------------------->

## Strategy for Issue Resolution

### Priority Break down by Problem Groups
Current Priorities After filtering through issues are as follows (ie. What will be worked on first):
1. Networking
2. Map Rework/Edits
3. Remapping/changing player character controler
4. Character Stats Rework/Simplification for in game use
5. Game Objectives
6. Spawning and Combat
	a. Heal Drops here
	b. Animation Synchronization 
7. Skill Creation
8. Menu + UI
9. Balancing

### Networking
As Networking is a key part of the game it is of the highest priority to finish synchronizing all key variables to ensure the game's mechanics are synchronized on all clients. The purpose for this being at the top of the list is because this is the key element that requires the most time to polish and is vital for the game to work. 

### Map Rework
The changes here can all be done in engine and should be relatively simple to edit within unity as well as adding decorations to populate the map as well as add any aditional features to the map with respect to the in game mechanics. This is important as it contains most of the aesthetic of the game from the player perspective. 

### Character Stats
Simplification of the stat system is needed to further make it usable by the players in a easy to understand method. 

### Game Objectives
Adding in the addition game objective features as promised in the requirements. This is important as it builds off of the core functionality of the game but also gives the matches content on top of the capture the flag aspect.

### Spawning and Combat
This includes everything from additional mechanics for combat such as healing item drops, player spawning and animations synchorinization. This is important for maintaing game flow for the player.

### Skill Creation
Skill creation is required to further enhance the different possible play styles for the different players.  Lower in the priority list as the amount of skills needed to prove game functionality isn't too high but the higher the amount the more polish the end product will be.

### Menu + UI
Most changes here will be superficial and quick to make. Not as important as it does not relate to the main game loop. Is however related to the polish of the game.

### Balance
Balancing the game will require lots of play testing as well as incremental tweaks. Will be last to be addressed as it assumes the rest of the game is working and functional. 