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


### Map

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|----------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| The dungeon map has holes. | 106, 164 | A revamp of the map and prefabs used in the map could resolve issues with empty spaces between tiles. | P2 | February 28, 2019 |
| Monsters can move through walls. | 171 | Need to look into how the map is baked (for navmesh agent of how monsters navigate) and fix issues with walls. A revamp of the map will resolve this issue. | P1 | February 28, 2019 |
| Able to walk through some walls. | 181 | Some of the walls do not have a collider, which will need to be fixed during map revamp. | P1 | February 28, 2019 |

### Networking

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|------------------------------------------------------------------|:---------------:|-------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Rotation of player not shown correctly on other player's screen. | 180 | The rotation of other players is not shown correctly due to networking issues, which need to be resolved as soon as possible. | P0 | February 28, 2019 |

### Game Objectives

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|----------------------------|-----------------|-----------------------------------------------------------------------------------------------|----------------|---------------|
| Description of the problem | Links to issues | Determine (and document) why that feedback was given and what is the real "problem" behind it | P0, P1, P2, P3 | Deadline date |

### Skills

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|---------------------------------|:---------------:|------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Can shoot skills through walls. | 174 | Revamp of a map could solve issues with colliders that may have resulted in skills shooting through walls. | P1 | February 28, 2019 |
| Add more skills. | 177 | This is already planned. | P1 | February 28, 2019 |
| Bouncing bolt path inconsistent. | 187 | The path of bouncing bolt is not predictable to users, which need to be resolved. | P3 | March 30, 2019 |

### Player Controls

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|----------------------------|-----------------|-----------------------------------------------------------------------------------------------|----------------|---------------|
| Description of the problem | Links to issues | Determine (and document) why that feedback was given and what is the real "problem" behind it | P0, P1, P2, P3 | Deadline date |

### Stats

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|--------------------------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Stat allocation for Player 2 is initially all 0. | 133, 176 | Initially, the stats for Player 2 is set to all 0, which is incorrect. This code logic needs to be resolved. | P1 | February 28, 2019 |
| Performing stat allocation on Player 2 does not behave as expected. | 133, 185 | There is currently a glitch with stat allocation on Player 2 (ie. incrementing/decrementing stats does not correspond to the correct stat being manipulated). This glitch will be looked into and resolved. | P1 | February 28, 2019 |

### Spawning and Death

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|--------------------------------------|:---------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|-------------------|
| Can enter walk animation while dead. | 144, 170 | Currently, the game simply rotates the model 90 degrees upon death and stops the model from moving. However, animation of walking is still possible. This needs to be resolved by using state machine in animations. | P2 | February 28, 2019 |

### Combat

| Description                | Issue Number(s) | Feedback                                                                                      | Priority       | Deadline      |
|----------------------------|-----------------|-----------------------------------------------------------------------------------------------|----------------|---------------|
| Description of the problem | Links to issues | Determine (and document) why that feedback was given and what is the real "problem" behind it | P0, P1, P2, P3 | Deadline date |

### Balancing

| Description | Issue Number(s) | Feedback | Priority | Deadline |
|-----------------------------------|:---------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|----------------|
| Pre-phase too short for Player 2. | 162 | User feels that Player 2 does not have enough time during pre-phase. Extending pre-phase and not allowing Player 1 to enter pre-phase before Player 2 could make the game more fair. | P3 | March 30, 2019 |
| Balance skill cooldowns. | 177 | User feels that the cooldowns are not balanced. Balancing of combat will be done after all combat issues are resolved. | P2 | March 30, 2019 |
| Hitboxes too large. | 186 | Balancing related to combat (such as hit boxes) will be done after combat is completed. Currently, the cube monsters in place are only placeholders and not the final monsters that will be implemented. Creation of the final monsters will take balancing of hit boxes into more consideration. | P3 | March 30, 2019 |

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

<!------------------------------ 3. Strategy for Issue Resolution ------------------------------->

## Strategy for Issue Resolution