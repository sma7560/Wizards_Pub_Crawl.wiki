Concept Overview
------
In a land abundant with sacred artifacts found in dangerous dungeons, do you choose to form a party to reclaim them, or be the one who hoards and defends them from would-be looters? Earn cards as either an Attacker or a Defender to boost skills in order to wipe the other team out. Play with up to 4 players in a 1 vs 1-3 head-to-head multiplayer dungeon crawler!

Player's Role, Goal, Motivation
------
#### a) Role
The player's role will depend entirely on whether the player is playing as the dungeon's defender or as an attacker invading the dungeon. As the defender, the player will play as a tactical strategist and dungeon master determined to stop any intruders from reaching the dungeon's depths no matter the cost. As the defender, the player will additionally be able to take on the role of a final boss monster determined to crush the paths of the attackers and stop them from reaching the dungeon's conclusion. As an attacker, the player's role will be an adventurer determined to explore and reach the final depths of the dungeon.
#### b) Goal
As the role of a defender, the goal of the player is to ultimately put a stop to the attackers invading the dungeon, with a secondary goal of collecting enough resources to do so in order to place obstacles in the attacker's path. As the role of an attacker, the player's goal is to reach the end of the dungeon in order to get their hands on the dungeon's greatest treasure. The secondary goal of the attacking player is to improve their character's abilities in order to help them realize their goal and ensure their victory.
#### c) Motivation
Players of the game will be able to face head to head in a competitive and asymmetrical multiplayer experience. They will be able to play with colleagues who may enjoy different styles of gameplay all in the same game, allowing them to independently strategize as a defender and watch others suffer, or work together as a team of attackers towards one common goal. Players will be able to experience uniquely competitive, challenging, and social gameplay that differs with every playthrough.

Genre
------
This category is split between the 2 modes of play, attacking and defending.
#### Attacker
Attackers will experience classic top-down dungeon-crawling gameplay, similar to the likes of Hammerwatch or Blinding of Isaac. With the different cards, the player character can be outfitted with different passive and active skills that will aid them in their quest. As the player progresses through the dungeon, they will earn points that they can use to purchase additional cards to bolster their abilities.
#### Defender
The role of the Defender will resemble that of an Real-time Strategy, where he/she must keep track of the attacker's movements and place obstacles, be it monsters or traps, accordingly. Defenders will need to properly manage resource points and either spend them on obstacles or to level themselves up in preparation for the final battle.

Theme
------
Here we delve more into the history and themes of our game, such as the backstory, character design, and character motivation (Why are the attackers intruding? Why/what is the defender defending?)

Design Goals
------
#### 1) Multiplayer
Describe the number of players on both sides. Describe how AI will work for attackers when less than 3 attackers (or maybe put this in a separate section).

#### 2) Progression
The game consists of three phases - the pre-phase, the dungeon phase, and the final boss phase.
1. **Pre-phase**: The pre-phase grants players time to prepare for the other phases. Attacker players are able to select and prepare the skills of the three attacker characters, and defenders are able to setup their card deck and familiarize themselves with the dungeon setup during this pre-phase. The pre-phase lasts for 1 minute and 30 seconds.
2. **Dungeon phase**: In this phase, the defender attempts to defend the dungeon from the attackers by spawning obstacles, and the attackers attempt to traverse the dungeon and successfully infiltrate it. In total, there are 2 levels of the dungeon which make up the dungeon phase. Each level of the dungeon has a time limit of 5 minutes, which may or may not be changed through special items, described later on in the document.
3. **Boss phase**: The boss phase is the final phase of the game, in which the defender plays as a final boss monster. During this phase, the attackers must work together to fight and defeat the defender player.

The game begins with a pre-phase, then progresses to the dungeon phase. There exists a pre-phase between the levels of the dungeon phase, as well as a pre-phase prior to the final boss phase. These additional pre-phases allow players time to setup and familiarize themselves with new skills or items gained from the previous level.

#### 3) Win Condition
The win conditions for the defender are as follows:
* Attacker characters lose all 6 lives from their shared lifepool. An attacker character loses a life when their health points reach 0 or below.
* Attackers are unable to reach the end point of the current level and time runs out.

The win condition for the attackers is as follows:
* Successfully complete each floor within the time limit and defeat the final boss without losing all 6 lives from the shared lifepool.

#### 4) Camera Model
Attacker - Top down camera model with moving fog of war. Think of the game "Don't Starve" during the night where there is limited visibility centered around the player.

Defender - Top down camera model following the lines of standard RTS and MOBA games.

#### 5) Deck Building

###### Deck mechanics: 
Defenders will utilize a card deck, and energy bar that recovers over time, to perform actions to defend the dungeon. The deck will be of size 8, and cards will be shuffled back in after all are used. To use cards, the defender will expand activation energy from their energy bar.

###### Card Properties:
Tier: This will determine how powerful a card is. The higher the tier, the more annoyed the opposing players will be. All tiers will not immediately be available, and will be unlocked with every new floor the attackers climb to.

Energy Cost: This is how much energy is required to activate a card. The stronger the card, the more it'll cost relative to cards in the same tier.

Type: Cards will fall into 3 categories:
* Monster: These cards will spawn enemies to attack the attackers.
* Curse: These cards will activate different effects on the attackers.
* Traps: These cards will spawn traps to attempt to affect the attackers.
* Boss: These cards can only be used to buff or add skills to the final boss form. Will not be usable before.

###### Building the Deck
Defenders can unlock new types of cards by purchasing them with resources, at the start of every new floor. Stronger cards, and higher tier cards will cost more resources. 

To get more resources:
* Resource rooms will generate x resources/ second as long as the room has not be compromised by attacker.

#### 6) Skillsets
Skills will mainly be divided into two main categories. There will be active skills which grant attacks or passive skills that buff the actual character. The flavor of the abilities will roughly follow traditional RPG tropes such as magic spells for a wizard or caster type character, temporary invisibility for rogue like characters and shield bashing for warrior type characters. The skills available to the attacking player will be divided into tiers, as players go through the dungeon floors, higher tier skills will unlock. The skill system for the player should be designed in such a way that it should be easy to expand and add additional skills.

#### 7) Scoring System
Attackers - Attacking players will be scored based on their ability to get through and complete the dungeon. To add variety to game play there will also be additional objectives that allow for attackers to further add to their score. Furthermore an in-game currency will be gained by the attacking players as they progress and overcome the dungeon obstacles spawned by the defending player.

Defenders - Defending players will be scored on their abilities to thwart attacking players. The score of the defending player will mostly be dependent on time or the number of lives lost by the attacking party. 

Unique Selling Points
------
Describe the points that make our game unique and why it should be marketed. Feel free to use point form.

Target Market
------
Describe our target audience; ie. age, platform. Justify why these people are our target audience.

Inspiration
------
Many parts of this game draws inspiration from existing games. Some major inspiration will be listed below:

###### Trine
Trine is an action/puzzle game set in a fantasy medieval world, where you play as 3 characters (by yourself, or co-op with others), a mage, a knight, and a rogue. Each character has unique skills to transverse unique traps. To succesfully beat each stage, the player will need to use different skills of different characters. The attackers in this game draws heavy inspiration from this theme. Attackers will have a diverse set of abilities to choose from, and a diverse range of skills will prove to be extremely helpful with transversing the dungeon succesfully.

###### Clash Royale
Clash royale is a 1v1 or 2v2 tower defense game, where each player has an time-replenishing "elixir" bar, of which they'll consume to play varying cards, with potentially different "elixir" costs. This game will use a similar model of how the defender plays each card.

