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
| Add error messages. | [81](../issues/81), [113](../issues/113), [161](../issues/161) | Currently, if users perform invalid actions (such as joining a game without entering a valid IP address), there is no feedback at all from the game. This can leave users in confusion on what the current state of the game is and why their action resulted in no feedback. Therefore, adding error messages would remove this confusion. Such examples where error messages would help include a message when failing to connect to an existing game (and why), failure to create a new game (and why), or stating a reason why players disconnected from the game. These error messages will be a simple pop-up on the UI, saved as a prefab, which is instantiated with the correct error message during certain situations. | P2 | March 1, 2019 |
| Add instructions or a tutorial. | [95](../issues/95), [111](../issues/111), [117](../issues/117), [154](../issues/154), [163](../issues/163) | Currently, a lot of game mechanics and controls have no description, leading to a lot of confusion on how the game operates and how to play. Therefore, adding a tutorial or instruction section could remedy a lot of the confusion regarding how to play the game and how the game works. For example, it was not clear to users that the game is competitive, as they thought that the other player was a teammate. Users also wanted a description of each stat and a list of all hotkeys/controls, as well as what their objectives are. These will all be addressed in the tutorial section under the "How to Play" menu (which currently has nothing), either as text with images, or a short playthrough tutorial if time permits. | P2 | March 30, 2019 |
| Add more options to the options menu. | [169](../issues/169) | User thinks that the options menu looks barren with only the volume option. More options such as master volume, volume for sfx, volume of music, and etc. were planned for future implementation, which would make the options menu seem less barren. Currently as it is irrelevant to core gameplay and is a nice to have feature for customizability, it will not be assigned a deadline.| P3 | -- |
| Add more content to the main menu. | [182](../issues/182) | User thinks that the main menu looks too simplistic, and that adding graphics would look better. This has already been planned, and we are looking to add footage of the dungeon to replace the current colour background. As it is not important to having a stable build of the game, it will have a later deadline. | P2 | March 15, 2019 |
| Join match button looks like a title. | [183](../issues/183) | Due to the placement of the "Join Match" button, user thought that it was a title. Moving the button below the IP address field can make it seem more like a button rather than a title. This is a surface level change and will not be assigned a deadline. | P3 | -- |
| Some UI elements are hard to see. | [175](../issues/175) | Particularly, Q and E elements on player UI is hard to see on a black background. A change in the colouring (such as an outline on the text) would fix this issue. | P3 | February 22, 2019 |
| Game options not persisting. | [105](../issues/105) | The volume option does not persist after finishing the game. This is a coding error, as the volume setting is not carried over from game scene to menu scene, and is reset back to the default of 100 (max volume). Though this will subtract from the overall user experience, it does not add to the gameplay, thus will not be assigned any deadlines. | P3 | -- |
| Incorrect spelling; vague descriptions. | [101](../issues/101), [111](../issues/111), [102](../issues/102), [127](../issues/127) | Text changes are quick fixes as it requires simply changing the existing text. The deadline for this issue should be the last thing to be looked at as it does not affect the gameplay in any way. However, it must be done before the final build as it will give a more polished user experience. | P3 | March 30, 2019 |
| Change volume slider. | [55](../issues/55), [123](../issues/123) | User is unable to drag volume slider all the way to the right or left. This was caused because the knob on the slider was hidden. This can be fixed by adding back the knob. Additionally, user suggests to add a mute button to volume options, which can be added if time permits. No deadline will be assigned to this issue as it is irrelevant to core game functionality. | P3 | -- |
| Network settings menu option doesn't do anything. | [151](../issues/151), [158](../issues/158) | This menu will be removed. As it does not affect core gameplay functionality, it is assigned a later deadline. | P3 | March 30, 2019 |
| There is an in-game graphics menu that doesn't do anything as it only offers one resolution and one preset (High). | [57](../issues/57), [157](../issues/157) | As the functionality for having graphics options does not add to the game in any way, it will be declared as out of scope for the final build within the next school term. As such, no deadline will be assigned. | P3 | -- |
| UI says player is joining "Forsaken" when it should say "Seekers". | [159](../issues/159) | We will alter the text to correctly display "Seekers". As this does not affect core gameplay functionality and is a simple fix, it will be given a later deadline. | P3 | February 28, 2019 |
| Display the maximum number of players allowed during a match. | [160](../issues/160) | We will add that to the UI. As the data should already be easily accessible in the data, this change should be quick. This should resolve any issues the player has with understanding the player constraints on the game. | P2 | February 15, 2019 |

Since menu and UI issues do not affect core gameplay, we've categorized them as Medium or Low priority. Menu and UI additions such as instructions or error messages will be worked on after all P0 and most P1 issues are closed - March 1 - 22 will be spent working on these issues, as well as and other P2 issues. While things like UI typos and unnecessary menus are low priority, they should not require much effort to patch. After the menu and UI additions, we will spend another week on these issues.
Susan is the lead UI designer and is in charge of patching these issues.

### Map

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|----------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| The dungeon map has holes. | [106](../issues/106), [109](../issues/109), [164](../issues/164) | A revamp of the map and prefabs used in the map could resolve issues with empty spaces between tiles. The tile prefabs will be changed during this time. This will be done at the same time as the map revamp, which should solve multiple issues including this one. | P2 | February 28, 2019 |
| Monsters can move through walls. | [92](../issues/92), [97](../issues/97), [171](../issues/171) | Need to look into how the map is baked (for navmesh agent of how monsters navigate) and fix issues with walls. A revamp of the map will resolve this issue, as the new map will need to be baked again, which will change how monsters navigate the map. | P1 | February 28, 2019 |
| Able to walk through some walls. | [49](../issues/49), [181](../issues/181) | Some of the walls do not have a collider, which will need to be fixed during map revamp. Each prefab used for tiles will be checked for a collider during this time. | P1 | February 15, 2019 |
| Artifact does not properly interact with map. | [53](../issues/53), [72](../issues/72), [98](../issues/98) | The artifact when dropped is embedded into the ground. Sometimes, it falls through completely. The fix is to have the artifact spawn a bit above ground, and have it "fall" down using gravity. Since this issue affects the game objectives and a core gameplay mechanic, it is deemed high priority and will be dealt with sooner. | P1 | February 15, 2019 |
| Part of the map cannot be walked on.| [65](../issues/65), [84](../issues/84), [97](../issues/97), [121](../issues/121), [124](../issues/124) |Since the walls are planes, they become invisible when viewed at certain angles, showing parts of the floor underneath. The player believes that they should be able to walk on that part of the floor when actually there is a wall preventing them doing so.  A rework of the walls will be needed. The plane wall issue will be resolved when the map gets a revamp. As such, even though this issue is not of the highest priority, it will be resolved along with many other map-related issues during the map revamp.| P2 | February 22, 2019 |
| Perspective change to see more elements of map. | [110](../issues/110), [122](../issues/122) | Players feel that map is too zoomed in, missing details which can be memorable in large rooms. We are currently considering switching to third-person perspective to fix map angle and perspective issues. | P1 | February 28, 2019 |
| Change map's visual textures to make for a more unique environment.| [110](../issues/110), [119](../issues/119), [120](../issues/120) | This is one of the few issues for the map that won't be focused on as it has no real impact on gameplay and is more of a nice to have. Thus, no deadline will be assigned. Changes will happen incrementally as other tasks are completed and time frees up. | P3 | -- |

Simon will work on patching the various collision issues on the map by looking at the wall/floor colliders and map geometry. This will be done alongside furnishing the dungeon with various objects to enhance its aesthetics. He and aims to be done by Feb 18. 

### Networking

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|------------------------------------------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Rotation of player not shown correctly on other player's screen. | [61](../issues/61), [180](../issues/180) | The rotation of other players is not shown correctly due to networking issues. This issue is most likely occurring on only the clients, as in-house testing does not show this issue for the host. More testing and research will need to be done for this issue to be resolved. However, as this is key to game flow and is essential to allow players to predict attacks from other players based on their rotation, it is required to be fixed as soon as possible. | P0 | February 15, 2019 |
| Scoreboard shown when more than 1 player is trying to create a dungeon, soft locking the game for the second player. | [87](../issues/87), [100](../issues/100), [107](../issues/107) | This networking and scoreboard issue needs to be fixed in the code. Error handling should fix it, however, it should be noted that this only happens when two instances of the game are running on the same machine. Due to it soft locking the game for the second player, it is deemed a high priority issue. | P0 | March  1, 2019 |
| Incorrect character was spawned. | [78](../issues/78) | This is a rare bug; further investigation is necessary as not enough feedback was found with respect to the issue. To our best assumptions, it should be a networking problem where the character state is not synchronized correctly. A possible fix is to send commands from the server to all clients to update the models used in each. As this isn't exactly a game breaking issue and is purely graphical, it will be placed behind other more pressing issues. | P2 | February 23, 2019 |
| Number of characters shows maximum of 2. | [77](../issues/77), [79](../issues/79) | Right now, the game is designed for a maximum of 2 players. We will need to add a network limitation to the number of players that can connect to the game to prevent these issues. The issues probably came up as the maximum number of players was poorly explained and we did not cap the number of players that can connect to the game. | P1 | March 1, 2019 |
| Error handling on occupied IP. | [107](../issues/107) | When running the game twice on the same computer, using the same IP for LAN causes the game to break as there is no proper error handling. This networking issue will need to be looked into ASAP as it is a bug related to the game running. | P0 | February 29, 2019 |
| LAN Lobby Listing. | [118](../issues/118) | This is a suggestion that might be implemented if there is time as it allows for easier connection/networking use for the player. It also will be more intuitive for players to connect to a game. However, this issue will most likely fall out of scope due to time constraints, and therefore will not be assigned a deadline. | P3 | -- |

Ethan will take a look at the networking syncing and softlock issues first, since the networking is a key aspect of the project. He aims to solve the issues by the end of reading week on Feb 25. The lower priority networking issues will be looked at afterwards.

### Game Objectives

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|------------------------------------------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Objectives status not updated. | [67](../issues/67), [135](../issues/135) | Objectives are not yet implemented, but are planned for implementation soon. Once complete, the placeholder element will be altered such that it will be functional. The timeline for this task will be broken down into its own parts. The deadline assigned pertains to the prototype for testing. | P1 | February 22, 2019 |
| If player has an artifact, it is not visible to other player. | [68](../issues/68) | Players should be able to see if the other player is currently holding an artifact or not to incentivise them to attack that player. This issue will need to be looked into, and is of high priority since it is related to a core gameplay mechanic. | P1 | February 28, 2019 |
| Provide players information on in game events such as the objective being claimed, etc. | [114](../issues/114) | This will give players more information to make decisions in game and place pressure on them. This issue came as a suggestion which will be considered with a later due date since it is very nice to have, but an extra feature not initially in our requirements. | P1 | March 30, 2019 |

The objectives portion of the game we planned was unfortunately not implemented in time for the testable build. A high priority for us is to have it working by the end of February, and will be worked on by Simon, Ethan, Susan, and Zihao. This feature will help add more depth to the gameplay and give players more to do.

### Skills & Combat

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|---------------------------------|:---------------:|------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Can shoot attacks and skills through walls. | [66](../issues/66), [174](../issues/174) | Adding colliders outside of the map to catch/despawn projectiles will make this issue less likely to happen again. This issue is of high priority because it can lead to potential bugs. | P1 | February 28, 2019 |
| Add more skills. | [177](../issues/177) | This is already planned. Although it is a P1 item, the deadline is with regards to creating a baseline of 10 skills. Any more that follow will be added when there is time. | P1 | February 28, 2019 |
| Skill shot does not follow direction of mouse when moving. | [63](../issues/63), [83](../issues/83) | The root of this problem is a networking one. However, if the issues that are related to this are actually referring to how the player determines/controls which directions their character is facing, it is currrently implemented how the issues describe; the cursor of the mouse determines the direction of the character thus making this not an issue. More details will be required to go into further detail. | P2 | -- |
| Bouncing bolt appears to bounce before hitting a wall. | [145](../issues/145), [187](../issues/187) | We will look into this. It could be related to the camera angle and/or the colliders. With a possible perspective change, this issue may be resolved even sooner, and will be looked into after our decision on a perspective change. | P2 | February 28, 2019 |
| Players can move, attack, and cast all at the same time. | [143](../issues/143) | We plan to rework it so that players cannot attack and cast simultaneously. This will force the player to limit their actions to only one at a time, streamlining the combat. Since this relates to the combat of the game, the deadline will be sooner. | P2 | February 13, 2019 |
| Players sometimes do not take damage when attacked by minions. | [76](../issues/76) | This issue will need to be looked into soon, and is of higher priority due to it being a major bug with combat. | P1 | February 15, 2019 |

Thien will look into these issues, first with the minion damage followed by the one where all actions can be performed simultaneously. Skills and attacks going through walls likely has to do with colliders and will be looked at by Simon. We will attempt to patch the simultaneous action issue by creating enums that serve as "states" for the player, though we may remove melee combat altogether in the future, both of which could help fix the issue.

### Player Controls

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|---------------------------------|:---------------:|------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Inconsistent moving speed. | [75](../issues/75), [126](../issues/126) | We will need to rework character movement to calculate the same movement speed for all directions. For the math of the code, it will need to change to normalize the currently used vector such that it will be consistent in magnitude for all directional input. As this is a quick change and largely affects gameplay, this issue will be looked into sooner.  | P2 | February 10, 2019 |
| Slow attack animation. | [88](../issues/88), [89](../issues/89), [90](../issues/90), [96](../issues/96), [137](../issues/137) | Animation will need to have the timing adjusted such that it feels more responsive. Currently the transition time between animations is too large. We may need to cut it out completely to get the response required for the player. Since the animation is purely graphical but vital in the responsiveness of our game, it is of medium priority. | P2 | February 28, 2019 |
| Press Enter key to join game. | [132](../issues/132) | Menus with integrated keyboard controls are currently a low priority as it falls out of current game scope. Thus, no deadline will be assigned. | P3 | -- |
| Add key remapping for spellcasting. | [70](../issues/70), [138](../issues/138) | Key remapping support is low priority for us at the moment. Basic functionality for this is already built into any Unity made game. This is also unimportant to the majority of the game. Thus, it will not be assigned a deadline. | P3 | -- |
| Add mouse-click to attack as an option. | [137](../issues/137) | We could offer different control schemes with or without the mouse, but this is low priority as well as out of scope. If there is time, it can be looked at to test which has better usability. As for now, no deadline will be assigned as time will be required to test. | P3 | -- |
| Revamp camera controls; add zooming to camera. | [139](../issues/139), [142](../issues/142) | We plan to fine tune the camera as we continue development. We are also considering switching to a third-person perspective. The deadline assigned to this is with respect to the decision on third person perspective. | P2 | February 1, 2019 |
| Add click-and-drag to rearrange skills. | [140](../issues/140) | Skills can already be rearranged by unequipping and re-equipping skills in the desired order. While this would streamline the process, it is a low priority and currently out of scope. | P3 | -- |
| Character model does not face the direction of movement. | [148](../issues/148) | This issue can be fixed by coding the model to rotate in sync with its movement direction, or by switching to a third-person perspective. This was also intended as such to give the player the ability to run and shoot off skills at the same time. Currently, this is not an issue that will be considered heavily and will be assigned no deadline. | P3 | -- |
| E button in corner does not do anything. | [155](../issues/155) | E was originally reserved for a currently unimplemented item system. We are deciding whether to keep or drop the system. Once a decision has been reached, the deadline will be revised. | P2 | February 1, 2019 |
| Mouse controls lock up. | [125](../issues/125) | In separate instances when the actions to try and recreate this issue were performed, the issue did not present itself. This control locking is currently under investigation as there isn't enough information from the submitted issue to recreate the error/bug. | P2 | February 22, 2019 |
| Characters should each have different appearances. | [153](../issues/153) | This is low priority as it does not affect game functionality. Additionally, some different character models already exist. Further unique appearances are out of scope. | P3 | -- |
| Players can perform actions during pre-phase. | [74](../issues/74) | The current code logic does not lock player actions during pre-phase. This state needs to be added. Once included, the issue should be resolved. Since this can have a negative effect on gameplay (ie. player dying during pre-phase), this issue has been given high priority and will be resolved soon. | P1 | February 10, 2019 |

We plan to change the current isometric camera to a third-person perspective, which could solve many of the issues listed such as discrepancies between player model direction and aiming, and invisible walls. We want to get this working by the end of reading week Feb 24. Other key mapping suggestions would be nice to have but are very low priority for us.

### Stats

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|--------------------------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Stat allocation for Player 2 is initially all 0. | [58](../issues/58), [93](../issues/93), [133](../issues/133), [176](../issues/176) | Initially, the stats for Player 2 is set to all 0, which is incorrect. This code logic needs to be resolved. The location to find the root cause is likely the networking aspect of the game. Potentially looking at a more server-oriented build would solve this issue. This task should be tackled with the rest of the networking tasks. As this affects core gameplay for Player 2, it is of high priority. | P1 | February 28, 2019 |
| Performing stat allocation on Player 2 does not behave as expected. | [59](../issues/59), [133](../issues/133), [185](../issues/185) | There is currently a glitch with stat allocation on Player 2 (ie. incrementing/decrementing stats does not correspond to the correct stat being manipulated). This glitch will be looked into and resolved. It is most likely happening due to networking issues. As this affects core gameplay for Player 2, it is of high priority. | P1 | February 28, 2019 |
| Attribute allocation does not affect gameplay. | [46](../issues/46), [52](../issues/52) | Character stats are not yet implemented and therefore currently do nothing. A stat rework will be done to address this, and will be looked into soon as it dictates the how the rest of our combat system will work. | P1 | February 22, 2019 |
| Explain each stat more. | [111](../issues/111) | Player stats need more explanation on how they affect the player. This item will be dependent on the stat rework for the game and as such will have a later due date. | P3 | March 15, 2019 |

We are planning an overhaul for our Character stats system that should help simplify it. This includes removal of stat allocation at the pregame phase and instead giving each character class predetermined stats. This can reduce player confusion in regards to the stats can fix the issues mentioned. This would have to be implemented before reading week on Feb 15.

### Spawning and Death

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|--------------------------------------|:---------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Can enter walk animation while dead. | [144](../issues/144), [170](../issues/170) | Currently, the game simply rotates the model 90 degrees upon death and stops the model from moving. However, animation of walking is still possible. This needs to be resolved by using a state machine for animations in code. Since this is a graphical issue but is obvious, it is of medium priority. | P2 | February 28, 2019 |
| Character cannot respawn due to monsters spawn camping them. | [47](../issues/47) | Monsters can follow the character to spawn, and stand over the location where characters respawn, preventing them from respawning. This will be fixed by making spawn points a "safe zone" which enemies cannot enter. This is considered urgent priority as it completely destroys the gameplay experience for the player who is being repeatedly killed. | P0 | February 10, 2019 |
| Enemies do not change aggro after killing a player. | [48](../issues/48), [94](../issues/94) | Enemies do not find a different target for aggro after successfully killing a player. This can be fixed by telling the monster algorithm to look for a new object with tag "Player" after it's current object with tag "Player" is changed to "Dead". This is of high priority as it is a core combat mechanic. | P1 | February 22, 2019 |
| Player health can go under 0. | [62](../issues/62), [94](../issues/94), [104](../issues/104) | Player's health can continue going down after hitting 0. Adding bounds to health as well as checks to make sure the value is always valid will solve the issue. This is of high priority as it is a big character state issue. | P1 | February 20, 2019 |
| Game continues after game over. | [69](../issues/69) | User noticed that they could still move and attack, and enemies would still do the same after game over. A function to "pause" the game on game over will be added. This is of high priority as we do not want gameplay to occur during parts of the game where it shouldn't, as it may skew or bug out the final scoreboard. | P1 | March 14, 2019 |
| Animations carry over after death. | [91](../issues/91) | User states that if the player casts a spell then dies immediately after, the spell animation still plays while player is dead. This happens because the death animation currently in place is not an animation at all. Utilizing the death state in the animator state machine should solve this. This is of low priority as it is purely graphical and does not affect gameplay. | P3 | March 1, 2019 |

First Simon and Susan will add the "pause" function to act as a Game Over, as well as patching Player health underflow; this should be completed Feb 25. Thien will work on patching the monster scripts so that they will not enter the spawn area, and so they can lock on to another player after they kill their target. Ethan can take a look at the animation issues and due to their relatively low priority, should be done by Mar 8.

### Balancing

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|-----------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|----------------|
| Pre-phase too short for Player 2. | [85](../issues/85), [86](../issues/86), [162](../issues/162) | User feels that Player 2 does not have enough time during pre-phase. Extending pre-phase and not allowing Player 1 to enter pre-phase before Player 2 could make the game more fair. However, these potential changes (ie. lobby phase) are currently out of scope due to time constraints. However, a ready button can be added and the timer can be extended. These will be more last minute additions and will have no set deadline. | P3 | -- |
| Balance skill cooldowns. | [177](../issues/177) | User feels that the cooldowns are not balanced. Balancing of combat will be done after all combat issues are resolved, and thus has a later deadline. | P2 | March 30, 2019 |
| Hitboxes too large. | [186](../issues/186) | Balancing related to combat (such as hit boxes) will be done after combat is completed. Currently, the cube monsters in place are only placeholders and not the final monsters that will be implemented. Creation of the final monsters will take balancing of hit boxes into more consideration. Due to this, the deadline for hitbox balancing will be later. | P3 | March 30, 2019 |
| Melee attacks are too weak. | [45](../issues/45), [128](../issues/128) | User finds that melee attacks are too weak compared to monster's melee attacks. We are deciding on potentially switching over to a ranged projectile system and removing melee attacks as it would make content creation simpler with reference to skills. As such, the fix for this will come at a later date. | P2 | March 30, 2019 |
| Deathball too slow. | [51](../issues/51) | User says the deathball skill is too slow, and makes navigating your character after casting it troublesome. A rework on deathball for balancing issues will be needed. Since this was initially intentional, this issue is of low priority. | P3 | March 30, 2019 |
| Different classes do not have different attributes. | [54](../issues/54) | Users say picking different classes has no difference in stats. This will be implemented soon along with the stat overhaul. | P2 | February 28, 2019 |
| Deathball kills its caster too easily. | [134](../issues/134) | Potential fixes include immobilizing the player while casting, or removing self damage altogether. A rework on deathball will be considered. | P2 | February 28, 2019 |
| Balance skill damage. | [115](../issues/115) | Balancing of damage will be done after combat is completed. Thus, the deadline will be later. | P2 | March 30, 2019 |

Similar to Menu and UI issues, these issues low priority but quick to tweak. Balancing requires a lot of playtesting and while we all aim to complete it by Mar 30, it will likely continue to be tweaked afterwards as well. The amount of time spent on balancing would depend on how functional the rest of the game is and how quickly we can patch higher priority issues.

### Other

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|-----------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|----------------|
| No Mac build. | [168](../issues/168) | User could not run the game due to them owning a Mac. A Mac build will be added to the game. The deadline is set to a later date as it simply needs to be added before or during the final build of the game. | P3 | March 30, 2019 |

Adding a Mac build is an easy fix and will be added by the end of January.

### Invalid Issues

| Description | Issue Number(s) | Feedback |
|----------------------------------------|:---------------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Blurry character model while moving. | [165](../issues/165) | User finds that the King character is blurry while walking south. This issue could not be reproduced, and is thus deemed as a non-issue. |
| Multiple models of the same character. | [166](../issues/166) | User states that facing south-west and moving up and down results in two character models imposed on each other. This issue could not be reproduced, and thus is deemed as a non-issue. |
| Add friendly fire among players. | [173](../issues/173) | This is intentional as this is a competitive game where players fight each other. Adding instructions or a tutorial describing the game objectives and mechanics would solve this confusion. A tutorial is already planned. |
| Artifact disappears after dying. | [178](../issues/178) | There is not much description in this issue. Not sure if the issuer meant when the player is holding the artifact and dies, or dies without picking up the artifact. If the issuer meant that the artifact disappears after player dies when the player is holding it, this is intentional. The player is supposed to pick up the artifact and return to their spawn point without dying. Adding instructions or a tutorial would resolve this confusion. |
| Add controller support. | [108](../issues/108), [179](../issues/179) | Although not a completely invalid issue, controller support is not in the requirements of the game. Support could be possible in the far future, but not within the scope of the school term. |
| Can destroy other skills with skills. | [156](../issues/156), [172](../issues/172) | This was intentional to add another layer of depth to combat. |
| Character clipping during movement. | [184](../issues/184) | User finds that King character clips during movement. More information is needed (ie. screenshot) to understand what the user means. |
| Character dies when colliding with wall. | [50](../issues/50) | User claims to have died when walking into a wall. More information is needed as we could not reproduce this issue. |
| Characters able to walk through objects. | [71](../issues/71) | This is intentional. |
| Player 2 was able to join Player 1's game, but not vice versa. | [73](../issues/73) | This issue could not be reproduced. |
| Give each character type different weapons. | [136](../issues/136) | We have no plans to give the models different weapons as it is not in our scope. |
| Pressing opposing directional movement keys result in no movement. | [82](../issues/82), [141](../issues/141) | This is working as intended. |
| Highlight position of other teammates. | [146](../issues/146) | This is currently a 1v1 competitive game. Submitter likely misinterpreted the game's objectives, but we will have a comprehensive How to Play section that should clear up confusion. |
| Add indicator of player lives remaining. | [149](../issues/149) | Players are intended to have infinite lives. Scoring and points are mainly based off of capturing artifacts and completing side objectives. Dying simply detracts from the time you have to complete objectives. We will address dying in the instructions/tutorial to clear up confusion. |
| Player attack fires in direction of movement. | [150](../issues/150) | Our current control scheme allows players to aim in any direction with the mouse even when moving. |
| Player takes damage when game is paused. | [152](../issues/152) | This is a live multiplayer game with no pause functionality present; this is working as intended. |
| When a new game starts, some text on the left side is blocked. | [147](../issues/147) | Could not be reproduced. |
| Display for number of characters connected is incorrect for Player 1. | [60](../issues/60) | Could not be reproduced. |
| Players can't gain score from killing minions. | [80](../issues/80) | This is intentional. The only way to gain score is to collect artifacts and complete objectives. This will be addressed in the instructions/how to play menu to clear up confusion. |
| Can reuse same IP address. | [56](../issues/56) | This is intentional and relates to our networking setup. |
| Bouncing bolt disappears when it touches the other player. | [64](../issues/64) | This is intentional. Skills can be used to attack other players. |
| All players disconnect from match when one player disconnects. | [81](../issues/81) | This is intentional, as the match cannot go on without all players. |
| Shrink map size. | [99](../issues/99) | We believe that the current map size fits our purposes. The user may have felt that it was too big due to the lack of activities and objectives, but these will be added to populate the map more. |
| Provide a mini-map. | [112](../issues/112) | We are not intending to provide a mini-map as this will add another layer of difficulty to the game. |
| Edit player name in-game. | [129](../issues/129) | This suggestion is outside of scope and irrelevant to core gameplay. |
| Stat distribution change suggestions. | [130](../issues/130) | The stat system for the prephase of the game is going to be changed such that there are no longer micro inputs to character stats. This suggestion then becomes irrelevant. |
| Moving skills around. | [131](../issues/131) | The game already has a method to move skills around the skill bar. Needlessly polishing it will be a poor allocation of time. |
| Allow players to save character pre-configurations. | [116](../issues/116) | This feature is currently not in our scope as we will likely not have time to implement it. |

<!------------------------------ 3. Priority Summary ------------------------------->

## Issue Priority Summary

### P0: Urgent Priority (4)

* Networking (3/6)
* Spawning and Death (1/6)

### P1: High Priority (18)

* Map (4/8)
* Networking (1/6)
* Game Objectives (3/3)
* Skills and Combat (3/6)
* Player Controls (1/12)
* Stats (3/4)
* Spawning and Death (3/6)

### P2: Medium Priority (23)

* Menu and UI (5/13)
* Map (3/8)
* Networking (1/6)
* Skills and Combat (3/6)
* Player Controls (5/12)
* Spawning and Death (1/6)
* Balancing (5/8)

### P3: Low Priority (24)

* Menu and UI (8/13)
* Map (1/8)
* Networking (1/6)
* Player Controls (6/12)
* Stats (1/4)
* Spawning and Death (1/6)
* Balancing (3/8)
* Other (1/1)
