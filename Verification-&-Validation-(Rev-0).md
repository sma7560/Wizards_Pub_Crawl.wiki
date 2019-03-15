**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

<!------------------------------ 1. General Information ------------------------------->

## General Information

### Purpose
The purpose of this document is to describe the automated testing in place for the project, which include both system tests for testing user scenarios, and unit tests to test each module in the game's code. This document also serves as a reader's guide to the verification and validation of the game by guiding the reader through each automated test and how to run them.

### Testing Tools
Unity's test tools are used to develop and run the automated tests. In addition, the test tools utilize the NUnit framework for basic unit testing and the NSubstitute framework for mocking external dependencies.

### Test Methodology
The tests in place are all automated, and are meant to be run during and after the development of the game in order to verify and validate the game's behaviour. The automation of the tests allow the developers to focus more on developing rather than manually running a test case after every change, ultimately improving efficiency and productivity. In addition, the tests also provide guidance on how the game should behave and what the developer must further implement to fulfill the test requirements. As such, these tests are written based off of the functional requirements listed in the [Requirements Document](https://github.com/lawlbit/GameNamePlaceHolder/wiki/Requirements-Document-(Rev-1)) to ensure that all desired game behaviour is accounted and tested for.

#### Unit Test Methodology
The unit tests are written to isolate and test each individual function in the code, and are done so using basic NUnit tests. Therefore, unit tests are run through "Edit Mode" in Unity's built-in Test Runner, as these tests do not require an instance of the game to run. These tests aim to test the actual code of the game written by the project members. It also important to note that only public methods are tested, and thus private methods are subsequently tested through the public method that uses it. Due to the nature of our game and its close ties with networking, most of the game's functionality is not done through basic unit tests, as the setup for networking requires an instance of the game to run.

#### System Test Methodology
The system tests are written to test user scenarios, as well as to test functionality that may require a running instance of the game. These tests can span multiple modules of code, even if they are testing a single interaction, and can include both code written by project members as well as Unity's functionality and other external dependencies. These tests are run through "Play Mode" in Unity's built-in Test Runner, as they require an instance of the game to be launched. Due to the game's close ties with networking, many of the automated tests are system tests, as a running instance of the game is needed for background setup of the test.

#### Link to Functional Requirements
The tests are based off of the functional requirements in the [Requirements Document](https://github.com/lawlbit/GameNamePlaceHolder/wiki/Requirements-Document-(Rev-1)), therefore, tests are linked to the corresponding functional requirement which it tests for, and vice versa. The detailed tables for each test lists which functional requirement it tests for, and the Requirements Document has been updated to include a "Test Cases" section in the functional requirement table description.

### How to Run the Tests
1. Download the project from the [GitHub repository](https://github.com/lawlbit/GameNamePlaceHolder).
2. Open the project with Unity, preferably with ver. 2018.2.10f1.
3. Open the Test Runner window from "Window > General > Test Runner".
4. Select "Edit Mode" from the Test Runner and select "Run All" to run all the unit tests.
5. Select "Play Mode" from the Test Runner and select "Run All" to run all the system tests.

Note that if Unity freezes (especially on Defender tests), it is likely because the scene hasn't had enough time to load yet. At the top of the problematic unit test scripts, timeToWait may need to be increased, or the problematic test will need to be run individually (select the problematic test and press "Run Selected").

### Test Location
Automated test scripts are located under "Assets > Tests". The tests are further broken down into two folders, where unit tests are located in the "Editor" folder and system tests are located in the "PlayModeTests" folder. Unit tests must be placed in the "Editor" folder in order for Unity to recognize them as Edit Mode tests.

<!------------------------------ 2. Unit Tests ------------------------------->

## Unit Test Description

### Character Movement

| ID: UT-CM1  | Test Type: Unit Test (Character Movement)                                                   |
|:------------|:--------------------------------------------------------------------------------------------|
| Test Name   | Calculate_ShouldReturnExpectedPositive                                                      |
| Requirement | FR-4                                                                                        |
| Description | Tests function Calculate() in CharacterMovement for expected value (normal, positive case). |

| ID: UT-CM2  | Test Type: Unit Test (Character Movement)                                       |
|:------------|:--------------------------------------------------------------------------------|
| Test Name   | Calculate_ShouldReturnZero                                                      |
| Requirement | FR-4                                                                            |
| Description | Tests function Calculate() in CharacterMovement for expected value (zero case). |

| ID: UT-CM3  | Test Type: Unit Test (Character Movement)                                         |
|:------------|:----------------------------------------------------------------------------------|
| Test Name   | Calculate_ShouldReturnExpectedNegative                                            |
| Requirement | FR-4                                                                              |
| Description | Tests function Calculate in CharacterMovement for expected value (negative case). |

| ID: UT-CM4  | Test Type: Unit Test (Character Movement)                                          |
|:------------|:-----------------------------------------------------------------------------------|
| Test Name   | GetSpeed_ShouldReturnExpectedPositive                                              |
| Requirement | FR-4                                                                               |
| Description | Tests function GetSpeed() in CharacterMovement for expected value (positive case). |

| ID: UT-CM5  | Test Type: Unit Test (Character Movement)                                      |
|:------------|:-------------------------------------------------------------------------------|
| Test Name   | GetSpeed_ShouldReturnZero                                                      |
| Requirement | FR-4                                                                           |
| Description | Tests function GetSpeed() in CharacterMovement for expected value (zero case). |

| ID: UT-CM6  | Test Type: Unit Test (Character Movement)                                      |
|:------------|:-------------------------------------------------------------------------------|
| Test Name   | GetSpeed_ShouldReturnZero_NegativeCase                                         |
| Requirement | FR-4                                                                           |
| Description | Tests function GetSpeed() in CharacterMovement for expected value of 0 given a negative speed (negative case). |

### Currency

| ID: UT-C1   | Test Type: Unit Test (Currency)                                                          |
|:------------|:-----------------------------------------------------------------------------------------|
| Test Name   | GainCurrency                                                                             |
| Requirement | FR-6, FR-30                                                                              |
| Description | Tests the GainCurrency() function, and that heroes gain the expected amount of currency. |

| ID: UT-C2   | Test Type: Unit Test (Currency)                                                          |
|:------------|:-----------------------------------------------------------------------------------------|
| Test Name   | UseCurrency                                                                              |
| Requirement | FR-16, FR-24                                                                             |
| Description | Tests the UseCurrency() function, and that heroes loses the expected amount of currency. |

| ID: UT-C3   | Test Type: Unit Test (Currency)                                             |
|:------------|:----------------------------------------------------------------------------|
| Test Name   | StartingCurrency_ShouldReturnExpected                                       |
| Requirement | FR-29                                                                       |
| Description | Tests that the player starts with the expected amount of starting currency. |

| ID: UT-C4   | Test Type: Unit Test (Currency)                                                    |
|:------------|:-----------------------------------------------------------------------------------|
| Test Name   | GetCurrency_ShouldReturnExpected                                                   |
| Requirement | FR-57                                                                              |
| Description | Tests the GetCurrency() function, and that it returns the expected currency value. |

### Character Stats

| ID: UT-CS1  | Test Type: Unit Test (Character Stats)                                             |
|:------------|:-----------------------------------------------------------------------------------|
| Test Name   | GetCurrentHealth_ShouldReturnExpectedPositive                                      |
| Requirement | FR-20                                                                              |
| Description | Tests the GetCurrentHealth() function, and that hero has the expected value of HP. |

| ID: UT-CS2  | Test Type: Unit Test (Character Stats)                                             |
|:------------|:-----------------------------------------------------------------------------------|
| Test Name   | SetGetCurrentHealth_ShouldReturnZero                                               |
| Requirement | N/A                                                                                |
| Description | Tests the Set and GetCurrentHealth() function, and that setting a negative value for health will result in current health of 0. |

| ID: UT-CS3  | Test Type: Unit Test (Character Stats)                                             |
|:------------|:-----------------------------------------------------------------------------------|
| Test Name   | TakeDamage_NoDefence_ShouldReturnExpected                                          |
| Requirement | FR-27, FR-54, FR-55                                                                |
| Description | Tests the TakeDamage() function, and that the hero's health after taking damage is as expected. |

| ID: UT-CS4  | Test Type: Unit Test (Character Stats)                                             |
|:------------|:-----------------------------------------------------------------------------------|
| Test Name   | TakeDamage_PositiveDefence_ShouldReturnExpected                                    |
| Requirement | FR-27, FR-54, FR-55                                                                |
| Description | Tests the TakeDamage() function with some defence, and that the hero's health after taking damage is as expected. |

### Enemy Controller

| ID: UT-EC1  | Test Type: Unit Test (Enemy Controller)            |
|:------------|:---------------------------------------------------|
| Test Name   | KillMe_ShouldDestroyEnemy                          |
| Requirement | N/A                                                |
| Description | Tests the KillMe() function in EnemyController, and that the enemy object does not exist upon death. |

### Skills

| ID: UT-SK1  | Test Type: Unit Test (Skills)                |
|:------------|:---------------------------------------------|
| Test Name   | Skills_SkillsMustHaveTier                    |
| Requirement | FR-15                                        |
| Description | Checks that all skills have associated tier. |

### Ability Manager

| ID: UT-AM1  | Test Type: Unit Test (Ability Manager)       |
|:------------|:---------------------------------------------|
| Test Name   | EquippedSkills_ExpectedMax4Equipped          |
| Requirement | FR-17                                        |
| Description | Checks that there are a max of 4 skills equipped. |

| ID: UT-AM2  | Test Type: Unit Test (Ability Manager)       |
|:------------|:---------------------------------------------|
| Test Name   | SwapSkills_EquippedSkillsChangeAsExpected          |
| Requirement | FR-14, FR-17                                        |
| Description | Checks the functionality of the SwapSkills() function, and that the equipped skills change to the swapped skill. Checks for each skill equip slot. |

| ID: UT-AM3  | Test Type: Unit Test (Ability Manager)       |
|:------------|:---------------------------------------------|
| Test Name   | EquipSkill_EquippedSkillsChangeAsExpected          |
| Requirement | FR-17                                        |
| Description | Checks the functionality of the EquipSkill() function, and that the equipped skills change accordingly. Checks for each skill equip slot. |

| ID: UT-AM4  | Test Type: Unit Test (Ability Manager)       |
|:------------|:---------------------------------------------|
| Test Name   | CastSkill_EquippedSkillsAreCast          |
| Requirement | FR-19                                        |
| Description | Checks the functionality of the CastSkill() function, and that the specified skill is cast. |

### Cards

| ID: UT-CA1  | Test Type: Unit Test (Cards)                           |
|:------------|:-------------------------------------------------------|
| Test Name   | CardMustHaveCost                                       |
| Requirement | FR-33                                                  |
| Description | Check that all cards have an associated currency cost. |

| ID: UT-CA2  | Test Type: Unit Test (Cards)                           |
|:------------|:-------------------------------------------------------|
| Test Name   | CardMustHaveTier                                       |
| Requirement | FR-34                                                  |
| Description | Check that all cards have an associated tier indicating its strength. |

| ID: UT-CA3  | Test Type: Unit Test (Cards)                           |
|:------------|:-------------------------------------------------------|
| Test Name   | CardMustBeOfTypesAvailable                             |
| Requirement | FR-35                                                  |
| Description | Check that all cards pertain to the types minion, trap, curse, or boss effect. |

### Character Combat

| ID: UT-CC1  | Test Type: Unit Test (Character Combat)                 |
|:------------|:-------------------------------------------------------|
| Test Name   | Attack_AttacksTarget_TargetTakesDamage                 |
| Requirement | FR-27, FR-28, FR-55                                    |
| Description | Checks the functionality of the Attack(target) method, and that the targeted object takes damage. |

### Hero Controller

| ID: UT-HC1  | Test Type: Unit Test (Hero Controller)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | KillMe_HeroObjectIsDestroyed                 |
| Requirement | FR-22, FR-23                                    |
| Description | Checks the functionality of the KillMe() method, and that the hero GameObject is destroyed. |

| ID: UT-HC2  | Test Type: Unit Test (Hero Controller)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | Start_PropertiesCorrectlyInitialized                 |
| Requirement | FR-9, FR-10, FR-11, FR-22, FR-26                                   |
| Description | Checks that all properties are correctly initialized when HeroController is started. Properties include Rigidbody, CharacterStats, CharacterCombat, Transform, Hero Camera, Attacker UI, and setting KnockedOut status to false. |

### Defender Controller

| ID: UT-DC1  | Test Type: Unit Test (Defender Controller)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | SpawnMonster_SpawnsMonsterObject                 |
| Requirement | FR-37, FR-52                                    |
| Description | Checks the functionality of the SpawnMonster() method, and that a monster object is spawned. |

| ID: UT-DC2  | Test Type: Unit Test (Defender Controller)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | SpawnTrap_SpawnsTrapObject                 |
| Requirement | FR-38                                    |
| Description | Checks the functionality of the SpawnTrap() method, and that a trap object is spawned. |

### Match Manager

| ID: UT-MM1  | Test Type: Unit Test (Match Manager)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | AddDefender_ShouldReturnTrue                 |
| Requirement | N/A                                    |
| Description | Tests the AddDefender() function in MatchManager, and that it returns the expected value. |

| ID: UT-MM2  | Test Type: Unit Test (Match Manager)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | AddDefender_ShouldReturnFalse                 |
| Requirement | N/A                                    |
| Description | Tests the AddDefender() function in MatchManager, and that it returns the expected value. |

| ID: UT-MM3  | Test Type: Unit Test (Match Manager)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | AddAttacker_ShouldReturnTrue                 |
| Requirement | FR-3                                    |
| Description | Tests the AddAttacker() function in MatchManager, and that attackers can be added if there are currently less than 3. |

| ID: UT-MM4  | Test Type: Unit Test (Match Manager)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | AddAttacker_ShouldReturnFalse                 |
| Requirement | FR-3                                    |
| Description | Tests the AddAttacker() function in MatchManager, and that additional attackers cannot be added if there are already 3. |

<!------------------------------ 3. System Tests ------------------------------->

## System Test Description

### Menu

| ID: ST-M1   | Test Type: System Test (Main Menu)                                                         |
|:------------|:-------------------------------------------------------------------------------------------|
| Test Name   | MainMenu_IsActive                                                                          |
| Requirement | FR-M1                                                                                      |
| Description | Checks that the main menu is the only active menu upon initial launch of the "Menu" scene. |

| ID: ST-M2   | Test Type: System Test (Main Menu)                                                         |
|:------------|:-------------------------------------------------------------------------------------------|
| Test Name   | ButtonsAreActive                                                                           |
| Requirement | FR-M1                                                                                      |
| Description | Checks that all buttons (Start Game, How to Play, Settings, Quit) are present and active on the main menu.  |

| ID: ST-M3   | Test Type: System Test (Main Menu)                                                                 |
|:------------|:---------------------------------------------------------------------------------------------------|
| Test Name   | StartGameButtonWorks                                                                               |
| Requirement | FR-M1                                                                                              |
| Description | Checks functionality of the Start Game button, and that it brings the user to the Start Game Menu. |

| ID: ST-M4   | Test Type: System Test (Main Menu)                                                                   |
|:------------|:-----------------------------------------------------------------------------------------------------|
| Test Name   | HowToPlayButtonWorks                                                                                 |
| Requirement | FR-M8                                                                                                |
| Description | Checks functionality of the How to Play button, and that it brings the user to the How to Play Menu. |

| ID: ST-M5   | Test Type: System Test (Main Menu)                                                             |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | SettingsButtonWorks                                                                            |
| Requirement | FR-M5                                                                                          |
| Description | Checks functionality of the Settings button, and that it brings the user to the Settings Menu. |

| ID: ST-M6   | Test Type: System Test (Main Menu)                                    |
|:------------|:----------------------------------------------------------------------|
| Test Name   | QuitButtonWorks                                                       |
| Requirement | FR-M9                                                                 |
| Description | Checks functionality of the Quit button by checking if the Quit button is clickable. Note that we cannot check the condition of whether the game has actually closed or not, because Unity's Application.Quit() function only works on builds of the game. Since automated testing is done in play mode, the Application.Quit() function does nothing and we cannot check if the game has actually quit. Ideally, we would want to automate this, but in this case, it is not possible due to automated tests running in play mode. |

| ID: ST-M7   | Test Type: System Test (Start Game Menu)                                                             |
|:------------|:-----------------------------------------------------------------------------------------------------|
| Test Name   | ButtonsAreActive                                                                                     |
| Requirement | FR-M2                                                                                                |
| Description | Checks that all buttons (New Match, Join Match, Back) are present and active on the Start Game Menu. |

| ID: ST-M8   | Test Type: System Test (Start Game Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | BackButtonWorks                                                                                |
| Requirement | FR-M10                                                                                         |
| Description | Checks functionality of the Back button on the Start Game Menu, and that it brings the user back to the main menu. |

| ID: ST-M9   | Test Type: System Test (Start Game Menu)                                                          |
|:------------|:--------------------------------------------------------------------------------------------------|
| Test Name   | NewMatchButtonWorks                                                                               |
| Requirement | FR-M3                                                                                             |
| Description | Checks functionality of the New Match button, and that it transitions the user to the next scene (pre-phase scene). |

| ID: ST-M10  | Test Type: System Test (New Match Menu)                                                        |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | BackButtonWorks                                                                                |
| Requirement | FR-M10                                                                                         |
| Description | Checks functionality of the Back button on the New Match Menu, and that it brings the user back to the Start Game menu. |

| ID: ST-M11  | Test Type: System Test (Join Match Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | ElementsAreActive                                                                              |
| Requirement | FR-M4                                                                                          |
| Description | Checks that all elements (Join Match button, IP Address input field, Back button) are present and active on the Join Match menu. |

| ID: ST-M12  | Test Type: System Test (Join Match Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | BackButtonWorks                                                                                |
| Requirement | FR-M10                                                                                         |
| Description | Checks functionality of the Back button on the Join Match Menu, and that it brings the user back to the Start Game menu. |

| ID: ST-M13  | Test Type: System Test (How to Play Menu)                                                            |
|:------------|:-----------------------------------------------------------------------------------------------------|
| Test Name   | ElementsAreActive                                                                                    |
| Requirement | FR-M8                                                                                                |
| Description | Checks that all elements (Instructions, Back button) are present and active on the How To Play menu. |

| ID: ST-M14  | Test Type: System Test (How to Play Menu)                                                      |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | BackButtonWorks                                                                                |
| Requirement | FR-M10                                                                                         |
| Description | Checks functionality of the Back button on the How to Play Menu, and that it brings the user back to the main menu. |

| ID: ST-M15  | Test Type: System Test (Settings Menu)                                                         |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | ElementsAreActive                                                                              |
| Requirement | FR-M5                                                                                          |
| Description | Checks that all elements (Volume slider, Graphics Quality, Back button) are present and active on the Settings menu. |

| ID: ST-M16  | Test Type: System Test (Settings Menu)                                                         |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | VolumeSliderWorks                                                                              |
| Requirement | FR-M7                                                                                          |
| Description | Checks the functionality of the volume slider and that the volume of the game changes when the slider is moved. |

| ID: ST-M17  | Test Type: System Test (Settings Menu)                                                         |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | GraphicsQualitySelectorWorks                                                                   |
| Requirement | FR-M7                                                                                          |
| Description | Checks the functionality of the graphics selector and that the graphics quality of the game changes when the selector is changed. |

### In-Game Menu

| ID: ST-IGM1 | Test Type: System Test (In-Game Menu)                       |
|:------------|:------------------------------------------------------------|
| Test Name   | DisplaysWhenEscPressed                                      |
| Requirement | FR-M6                                                       |
| Description | Checks that when ESC is pressed, the in-game menu displays. |

| ID: ST-IGM2 | Test Type: System Test (In-Game Menu)                                  |
|:------------|:-----------------------------------------------------------------------|
| Test Name   | DisplaysOptionsMenu                                                    |
| Requirement | FR-M6                                                                  |
| Description | Checks that the Options menu is the only menu active upon initial launch of the in-game menu. |

| ID: ST-IGM3 | Test Type: System Test (Options Menu)                                  |
|:------------|:-----------------------------------------------------------------------|
| Test Name   | OptionsMenu_ResumeButtonWorks                                          |
| Requirement | FR-M6                                                                  |
| Description | Checks that the in-game menu closes when the Resume button is pressed. |

| ID: ST-IGM4 | Test Type: System Test (Options Menu)                                             |
|:------------|:----------------------------------------------------------------------------------|
| Test Name   | OptionsMenu_SettingsButtonWorks                                                   |
| Requirement | FR-M5                                                                             |
| Description | Checks that the Settings menu becomes active when the Settings button is pressed. |

| ID: ST-IGM5 | Test Type: System Test (Options Menu)                                     |
|:------------|:--------------------------------------------------------------------------|
| Test Name   | OptionsMenu_QuitButtonWorks                                               |
| Requirement | FR-M6                                                                     |
| Description | Checks that the Quit menu becomes active when the Quit button is pressed. |

| ID: ST-IGM6 | Test Type: System Test (Settings Menu)                                    |
|:------------|:--------------------------------------------------------------------------|
| Test Name   | SettingsMenu_GraphicsButtonWorks                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that the Graphics menu becomes active when the Graphics button is pressed. |

| ID: ST-IGM7 | Test Type: System Test (Settings Menu)                                    |
|:------------|:--------------------------------------------------------------------------|
| Test Name   | SettingsMenu_AudioButtonWorks                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that the Audio menu becomes active when the Audio button is pressed. |

| ID: ST-IGM8 | Test Type: System Test (Settings Menu)                                    |
|:------------|:--------------------------------------------------------------------------|
| Test Name   | SettingsMenu_NetworkButtonWorks                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that the Network menu becomes active when the Network button is pressed. |

| ID: ST-IGM9 | Test Type: System Test (Settings Menu)                                    |
|:------------|:--------------------------------------------------------------------------|
| Test Name   | SettingsMenu_BackButtonWorks                                          |
| Requirement | FR-M10                                                                     |
| Description | Checks that the Back button on the Settings menu works, and that it returns to the Options menu. |

| ID: ST-IGM10 | Test Type: System Test (Quit Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | QuitMenu_NoButtonWorks                                          |
| Requirement | FR-M10                                                                     |
| Description | Checks that the No button on the Quit menu returns the user to Options menu. |

| ID: ST-IGM11 | Test Type: System Test (Quit Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | QuitMenu_YesButtonWorks                                          |
| Requirement | FR-M9                                                                     |
| Description | Checks that the Yes button on the Quit menu returns the user to the main menu. |

| ID: ST-IGM12 | Test Type: System Test (Graphics Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | GraphicsMenu_ElementsAreActive                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that all important elements (quality selector, resolution selector) are present and active on the in-game Graphics menu. |

| ID: ST-IGM13 | Test Type: System Test (Graphics Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | GraphicsMenu_BackButtonWorks                                          |
| Requirement | FR-M10                                                                     |
| Description | Checks that the Back button on the Graphics menu brings the user back to the Settings menu. |

| ID: ST-IGM14 | Test Type: System Test (Graphics Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | GraphicsMenu_QualitySelectorOptionsAreExpected                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that the options of the quality selector in the in-game Graphics menu are the expected values (High, Medium, Low). |

| ID: ST-IGM15 | Test Type: System Test (Graphics Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | GraphicsMenu_QualitySelectorWorks                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks the functionality of the quality selector in the in-game Graphics menu. Checks that when the selection is changed, the game's quality changes. |

| ID: ST-IGM16 | Test Type: System Test (Graphics Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | GraphicsMenu_ResolutionSelectorOptionsAreExpected                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that the options of the resolution selector in the in-game Graphics menu are the expected values (1920x1080, 1280x720). |

| ID: ST-IGM17 | Test Type: System Test (Graphics Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | GraphicsMenu_ResolutionSelectorWorks                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks the functionality of the resolution selector in the in-game Graphics menu. Checks that when the selection is changed, the game's resolution changes. |

| ID: ST-IGM18 | Test Type: System Test (Audio Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | AudioMenu_ElementsAreActive                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks that all element(s) (volume selector) are present and active on the in-game Audio menu. |

| ID: ST-IGM19 | Test Type: System Test (Audio Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | AudioMenu_VolumeSliderWorks                                          |
| Requirement | FR-M7                                                                     |
| Description | Checks the functionality of the volume slider on the in-game Audio menu, and that the volume of the game changes as the slider is changed. |

| ID: ST-IGM20 | Test Type: System Test (Audio Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | AudioMenu_BackButtonWorks                                          |
| Requirement | FR-M10                                                                     |
| Description | Checks that the Back button on the Audio menu brings the user back to the Settings menu. |

| ID: ST-IGM21 | Test Type: System Test (Network Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | NetworkMenu_ElementsAreActive                                          |
| Requirement | FR-M6                                                                     |
| Description | Checks that the HostIp element is present and active on the in-game Network menu. |

| ID: ST-IGM22 | Test Type: System Test (Network Menu)                                    |
|:-------------|:--------------------------------------------------------------------------|
| Test Name   | NetworkMenu_BackButtonWorks                                          |
| Requirement | FR-M10                                                                     |
| Description | Checks that the Back button on the Network menu brings the user back to the Settings menu. |

### Attacker Pre-phase

| ID: ST-AP1  | Test Type: System Test (Attacker Pre-phase)                          |
|:------------|:---------------------------------------------------------------------|
| Test Name   | SelectSkills                                                         |
| Requirement | FR-1                                                                 |
| Description | Checks that attackers can select their skills from available skills during the pre-phase. |

| ID: ST-AP2  | Test Type: System Test (Attacker Pre-phase)                          |
|:------------|:---------------------------------------------------------------------|
| Test Name   | SelectHeroAppearance                                                 |
| Requirement | FR-2                                                                 |
| Description | Checks that attackers can select their appearance from a list of presets during the pre-phase. |

### Attacker Input

| ID: ST-AI1  | Test Type: System Test (Character Movement)                                                    |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | MovesAlongXAxis_Right                                                                          |
| Requirement | FR-4                                                                                           |
| Description | Checks functionality of character movement along the x-axis (right).                           |

| ID: ST-AI2  | Test Type: System Test (Character Movement)                                                    |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | MovesAlongXAxis_Left                                                                           |
| Requirement | FR-4                                                                                           |
| Description | Checks functionality of character movement along the x-axis (left).                            |

| ID: ST-AI3  | Test Type: System Test (Character Movement)                                                    |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | MovesAlongZAxis_Up                                                                             |
| Requirement | FR-4                                                                                           |
| Description | Checks functionality of character movement along the z-axis (up).                              |

| ID: ST-AI4  | Test Type: System Test (Character Movement)                                                    |
|:------------|:-----------------------------------------------------------------------------------------------|
| Test Name   | MovesAlongZAxis_Down                                                                           |
| Requirement | FR-4                                                                                           |
| Description | Checks functionality of character movement along the z-axis (down).                            |

| ID: ST-AI5  | Test Type: System Test (Character Attack)                                                              |
|:------------|:-------------------------------------------------------------------------------------------------------|
| Test Name   | PerformBasicAttack                                                                                     |
| Requirement | FR-18                                                                                                  |
| Description | Checks functionality of hero basic attack, and that a basic attack is performed when space is pressed. |

| ID: ST-AI6  | Test Type: System Test (Character Skill)              |
|:------------|:------------------------------------------------------|
| Test Name   | PerformSkill_1                                        |
| Requirement | FR-19                                                 |
| Description | Checks functionality of hero skill casting for key 1, and when 1 is pressed, equipped skill is performed. |

| ID: ST-AI7  | Test Type: System Test (Character Skill)              |
|:------------|:------------------------------------------------------|
| Test Name   | PerformSkill_2                                        |
| Requirement | FR-19                                                 |
| Description | Checks functionality of hero skill casting for key 2, and when 2 is pressed, equipped skill is performed. |

| ID: ST-AI8  | Test Type: System Test (Character Skill)              |
|:------------|:------------------------------------------------------|
| Test Name   | PerformSkill_3                                        |
| Requirement | FR-19                                                 |
| Description | Checks functionality of hero skill casting for key 3, and when 3 is pressed, equipped skill is performed. |

| ID: ST-AI9  | Test Type: System Test (Character Skill)              |
|:------------|:------------------------------------------------------|
| Test Name   | PerformSkill_4                                        |
| Requirement | FR-19                                                 |
| Description | Checks functionality of hero skill casting for key 4, and when 4 is pressed, equipped skill is performed. |

| ID: ST-AI10 | Test Type: System Test (Character Items)                                                              |
|:------------|:------------------------------------------------------------------------------------------------------|
| Test Name   | UseItem_Q                                                                                             |
| Requirement | FR-21, FR-56                                                                                          |
| Description | Checks functionality of hero item usage for key Q, and that when Q is pressed, equipped item is used. |

| ID: ST-AI11 | Test Type: System Test (Character Items)                                                              |
|:------------|:------------------------------------------------------------------------------------------------------|
| Test Name   | UseItem_E                                                                                             |
| Requirement | FR-21, FR-56                                                                                          |
| Description | Checks functionality of hero item usage for key E, and that when E is pressed, equipped item is used. |

| ID: ST-AI12 | Test Type: System Test (Character Items)                                                              |
|:------------|:------------------------------------------------------------------------------------------------------|
| Test Name   | UseItem_R                                                                                             |
| Requirement | FR-21, FR-56                                                                                          |
| Description | Checks functionality of hero item usage for key R, and that when R is pressed, equipped item is used. |

| ID: ST-AI13 | Test Type: System Test (Character Movement)                              |
|:------------|:-------------------------------------------------------------------------|
| Test Name   | KnockedOut_NoCharacterMovement                                           |
| Requirement | FR-23                                                                    |
| Description | Checks that character movement is not possible when hero is knocked out. |

| ID: ST-AI14 | Test Type: System Test (Item Interaction)                     |
|:------------|:--------------------------------------------------------------|
| Test Name   | InteractWithItem_F                                            |
| Requirement | FR-5                                                          |
| Description | Checks functionality of hero item interaction with the F key. |

| ID: ST-AI15 | Test Type: System Test (Door Interaction)                     |
|:------------|:--------------------------------------------------------------|
| Test Name   | InteractWithDoor_F                                            |
| Requirement | FR-7                                                          |
| Description | Checks functionality of hero door interaction with the F key, and that the door opens/closes as a result. |

| ID: ST-AI16 | Test Type: System Test (Open Status/Inventory Window)                         |
|:------------|:------------------------------------------------------------------------------|
| Test Name   | OpenStatusInventoryWindow_I                                                   |
| Requirement | FR-8                                                                          |
| Description | Checks that the hero status/inventory window opens when the key I is pressed. |

| ID: ST-AI17 | Test Type: System Test (Open Skills Window)                         |
|:------------|:--------------------------------------------------------------------|
| Test Name   | OpenSkillsWindow_K                                                  |
| Requirement | FR-13                                                               |
| Description | Checks that the hero skills window opens when the key K is pressed. |

| ID: ST-AI18 | Test Type: System Test (Teammate Revival Interaction)               |
|:------------|:--------------------------------------------------------------------|
| Test Name   | ReviveKnockedOutTeammate_F                                          |
| Requirement | FR-25                                                               |
| Description | Checks functionality of teammate revival with F key, and that the knocked out teammate is revived. |

| ID: ST-AI19 | Test Type: System Test (Character Interaction)                          |
|:------------|:------------------------------------------------------------------------|
| Test Name   | KnockedOut_NoInteractions_F                                             |
| Requirement | FR-23                                                                   |
| Description | Checks that all interactions are not possible when hero is knocked out. |

| ID: ST-AI20 | Test Type: System Test (Skills)                                         |
|:------------|:------------------------------------------------------------------------|
| Test Name   | UnlockNewSkill                                                          |
| Requirement | FR-14, FR-16                                                            |
| Description | Checks that the player is able to unlock new skills if they possess the necessary resources to do so. |

| ID: ST-AI21 | Test Type: System Test (Skills)                                         |
|:------------|:------------------------------------------------------------------------|
| Test Name   | CannotUnlockNewSkill_NoResources                                        |
| Requirement | FR-16                                                                   |
| Description | Checks that the player is unable to unlock new skills upon attempting to do so if they do not possess the necessary resources. |

### Attacker State

| ID: ST-AS1  | Test Type: System Test (Hero Initialization)                      |
|:------------|:------------------------------------------------------------------|
| Test Name   | HeroInitialization_HeroCamInstantiated                            |
| Requirement | FR-26                                                             |
| Description | Checks that the hero camera is instantiated when hero is spawned. |

| ID: ST-AS2  | Test Type: System Test (Hero Initialization)                      |
|:------------|:------------------------------------------------------------------|
| Test Name   | HeroInitialization_AttackerUIInstantiated                         |
| Requirement | FR-9, FR-10, FR-11                                                |
| Description | Checks that the attacker UI is instantiated when hero is spawned. |

| ID: ST-AS3  | Test Type: System Test (Hero Initialization)                   |
|:------------|:---------------------------------------------------------------|
| Test Name   | HeroInitialization_AtMaxHealth                                 |
| Requirement | FR-20                                                          |
| Description | Checks that the hero starts off with max health upon spawning. |

| ID: ST-AS4  | Test Type: System Test (Hero Initialization)                                           |
|:------------|:---------------------------------------------------------------------------------------|
| Test Name   | HeroInitialization_NotKnockedOut                                                       |
| Requirement | FR-22                                                                                  |
| Description | Checks that the hero is not in knocked out status when they are spawned at max health. |

| ID: ST-AS5  | Test Type: System Test (Hero Knocked Out)                                  |
|:------------|:---------------------------------------------------------------------------|
| Test Name   | HeroKnockedOut_AtZeroHealth                                                |
| Requirement | FR-22                                                                      |
| Description | Checks that the hero is at knocked out status when their health reaches 0. |

| ID: ST-AS6  | Test Type: System Test (Attacker UI)                                       |
|:------------|:---------------------------------------------------------------------------|
| Test Name   | AttackerUI_ElementsAreActive                                               |
| Requirement | FR-9, FR-10, FR-11, FR-58                                                  |
| Description | Checks that all elements are present on the Attacker UI (skills, HP, items, game status, objectives list, current currency). |

| ID: ST-AS7  | Test Type: System Test (Attacker UI - Objectives)                          |
|:------------|:---------------------------------------------------------------------------|
| Test Name   | AttackerUI_Objectives_ElementsAreActive                                    |
| Requirement | FR-9                                                                       |
| Description | Checks that all elements for the objectives list is present in the Attacker UI (objective1, objective2, objective3). |

| ID: ST-AS8  | Test Type: System Test (Attacker UI - Skills)                                                      |
|:------------|:---------------------------------------------------------------------------------------------------|
| Test Name   | AttackerUI_Skills_ElementsAreActive                                                                |
| Requirement | FR-10                                                                                              |
| Description | Checks that all important elements in skills is present and correctly active/inactive in the Attacker UI (skills 1-4 are initially active, and cooldown indicators 1-4 are initially inactive). |

| ID: ST-AS9  | Test Type: System Test (Attacker UI - Skills)                                             |
|:------------|:------------------------------------------------------------------------------------------|
| Test Name   | AttackerUI_Skills_CooldownIndicatorsAreActive                                             |
| Requirement | FR-11                                                                                     |
| Description | Checks that the cooldown indicator appears when skills are used. Tests all skills 1 to 4. |

| ID: ST-AS10 | Test Type: System Test (Attacker Death)                                |
|:------------|:-----------------------------------------------------------------------|
| Test Name   | HeroStatus_DeathWorks                                                  |
| Requirement | FR-22                                                                  |
| Description | Checks that the hero dies after x amount of time of being knocked out. |

| ID: ST-AS11 | Test Type: System Test (Attacker Respawn)                           |
|:------------|:--------------------------------------------------------------------|
| Test Name   | HeroStatus_RespawnWorks                                             |
| Requirement | FR-24                                                               |
| Description | Checks that the hero respawns after x amount of time of being dead. |

| ID: ST-AS12 | Test Type: System Test (Health)                                     |
|:------------|:--------------------------------------------------------------------|
| Test Name   | HealthPresentOnAllEnemies                                           |
| Requirement | FR-58                                                               |
| Description | Checks that the health bar element is present for all enemy characters. |

### Combat

| ID: ST-C1   | Test Type: System Test (Combat)                                     |
|:------------|:--------------------------------------------------------------------|
| Test Name   | HeroTakesDamageFromMonster                                          |
| Requirement | FR-27                                                               |
| Description | Checks that hero HP decreases when attacked by an enemy. |

| ID: ST-C2   | Test Type: System Test (Combat)                                     |
|:------------|:--------------------------------------------------------------------|
| Test Name   | MonsterDoesNotTakeDamage                                            |
| Requirement | N/A                                                                 |
| Description | Checks that enemy HP does not change when not attacked by the hero. |

| ID: ST-C3   | Test Type: System Test (Combat)                                     |
|:------------|:--------------------------------------------------------------------|
| Test Name   | MonsterTakesDamageFromHero                                          |
| Requirement | FR-55                                                               |
| Description | Checks that enemy HP has decreased when attacked by the hero. |

| ID: ST-C4   | Test Type: System Test (Combat)                                     |
|:------------|:--------------------------------------------------------------------|
| Test Name   | MonsterDies                                          |
| Requirement | NFR-20                                                                 |
| Description | Checks that enemy has died when hero has killed the enemy and its HP has reached 0. |

| ID: ST-C5   | Test Type: System Test (Combat)                                     |
|:------------|:--------------------------------------------------------------------|
| Test Name   | HeroKnockedOut                                          |
| Requirement | FR-22                                                                 |
| Description | Checks that hero is knocked out when hero is killed by monster and reaches 0 hp. |

| ID: ST-C6   | Test Type: System Test (Combat, Currency)                           |
|:------------|:--------------------------------------------------------------------|
| Test Name   | MonsterDies_HeroGainsCurrency                                       |
| Requirement | FR-6                                                                |
| Description | Checks that hero has gained currency upon defeating a monster.      |

| ID: ST-C7   | Test Type: System Test (Boss Combat)                                |
|:------------|:--------------------------------------------------------------------|
| Test Name   | BossTakesDamageFromHero                                             |
| Requirement | FR-28, FR-55                                                        |
| Description | Checks that boss HP has decreased when attacked by the hero.        |

| ID: ST-C8   | Test Type: System Test (Trap)                          |
|:------------|:-------------------------------------------------------|
| Test Name   | HeroTakesDamageFromTrap                                |
| Requirement | FR-27, FR-55                                           |
| Description | Checks that hero HP decreases when stepping on a trap. |

| ID: ST-C9   | Test Type: System Test (Enemy Follow)                  |
|:------------|:-------------------------------------------------------|
| Test Name   | MonsterFollowsHero_HeroNoMovement                      |
| Requirement | FR-53                                                  |
| Description | Checks that the monster follows the hero by checking that the distance between monster and hero gets smaller when hero does not move. |

### Defender Pre-phase

| ID: ST-DP1  | Test Type: System Test (Defender Pre-phase)                         |
|:------------|:--------------------------------------------------------------------|
| Test Name   | StartingCurrency_IsExpected                                         |
| Requirement | FR-29                                                               |
| Description | Checks that the defender is given the expected starting currency at the beginning of the pre-phase. |

| ID: ST-DP2  | Test Type: System Test (Purchase Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | PurchaseCards_Successful                                            |
| Requirement | FR-30, FR-32                                                        |
| Description | Checks that the defender can purchase cards from the card shop if they have enough currency. |

| ID: ST-DP3  | Test Type: System Test (Purchase Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | PurchaseCards_Failure_NotEnoughCurrency                             |
| Requirement | FR-32                                                               |
| Description | Checks that the defender cannot purchase cards from the card shop if they do not have enough currency. |

| ID: ST-DP4  | Test Type: System Test (Purchase Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | PurchaseBossEffectCard_EffectIsApplied                              |
| Requirement | FR-36, FR-40                                                        |
| Description | Checks that the upon purchase of a boss effect card, the card's effect takes place on the boss character. |

### Defender Dungeon Input

| ID: ST-DI1  | Test Type: System Test (Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | Cards_DraftDeckWorks                              |
| Requirement | FR-31                                                        |
| Description | Checks the functionality of selecting cards to draft a deck, and that the cards selected stay in the deck. |

| ID: ST-DI2  | Test Type: System Test (Minion Cards)                             |
|:------------|:------------------------------------------------------------------|
| Test Name   | MinionCard_SpawnsMinonsOnUse                                      |
| Requirement | FR-36, FR-37, FR-52                                               |
| Description | Checks the functionality of using a minion card, and that minions spawn upon use. |

| ID: ST-DI3  | Test Type: System Test (Minion Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | MinionCard_SpawnedMinionsAreAtFullHp                              |
| Requirement | FR-37                                                        |
| Description | Checks that minions are at full health upon spawn. |

| ID: ST-DI4  | Test Type: System Test (Trap Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | TrapCard_SpawnsTrapsOnUse                              |
| Requirement | FR-36, FR-38                                                        |
| Description | Checks the functionality of using a trap card, and that traps spawn upon use. |

| ID: ST-DI5  | Test Type: System Test (Curse Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | CurseCard_ActivatesCurseOnUse                              |
| Requirement | FR-36, FR-39                                                        |
| Description | Checks the functionality of using a curse card, and that the curse activates upon use. |

| ID: ST-DI6  | Test Type: System Test (Cards)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | CardUse_Failure_NoEnergy                              |
| Requirement | FR-45                                                        |
| Description | Checks that card use is not possible if the defender does not have enough energy to use the card. |

| ID: ST-DI7  | Test Type: System Test (Defender Camera)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | DefenderCamera_MovesUponInput                              |
| Requirement | FR-42                                                        |
| Description | Checks the functionality of the defender camera, and that is moveable with player input. |

### Defender Dungeon State

| ID: ST-DS1  | Test Type: System Test (Defender Initialization)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | Initialization_DefenderCameraInstantiated                           |
| Requirement | FR-41, FR-46                                                        |
| Description | Checks that the defender camera is instantiated when defender mode starts. |

| ID: ST-DS2  | Test Type: System Test (Defender Initialization)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | Initialization_DefenderUIInstantiated                           |
| Requirement | FR-43, FR-44                                                        |
| Description | Checks that the Defender UI is instantiated when defender mode starts. |

| ID: ST-DS3  | Test Type: System Test (Defender UI)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | DefenderUI_ElementsAreActive                           |
| Requirement | FR-43, FR-44, FR-57                                                 |
| Description | Checks that all elements (currency, energy, cards, minimap) are present in the Defender UI. |

| ID: ST-DS4  | Test Type: System Test (Defender UI)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | DefenderUI_Energy_StartingEnergyIsMax                           |
| Requirement | FR-44                                                        |
| Description | Checks that the starting energy is equal to the max value when first launching defender mode. |

| ID: ST-DS5  | Test Type: System Test (Defender UI)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | DefenderUI_Cards_8CardsPresent                           |
| Requirement | FR-31                                                        |
| Description | Checks that there are 8 cards present in the Defender UI. |

| ID: ST-DS6  | Test Type: System Test (Health)                             |
|:------------|:--------------------------------------------------------------------|
| Test Name   | HealthPresentOnAllCharacters                           |
| Requirement | FR-58                                                        |
| Description | Checks that health is present on all characters (enemies, heroes). |

### Defender Boss Input

| ID: ST-DB1  | Test Type: System Test (Defender Boss)                               |
|:------------|:---------------------------------------------------------------------|
| Test Name   | MovesAlongXAxis_Right                                                |
| Requirement | FR-47                                                                |
| Description | Checks functionality of character movement along the x-axis (right). |

| ID: ST-DB2  | Test Type: System Test (Defender Boss)                               |
|:------------|:---------------------------------------------------------------------|
| Test Name   | MovesAlongXAxis_Left                                                 |
| Requirement | FR-47                                                                |
| Description | Checks functionality of character movement along the x-axis (left).  |

| ID: ST-DB3  | Test Type: System Test (Defender Boss)                             |
|:------------|:-------------------------------------------------------------------|
| Test Name   | MovesAlongZAxis_Up                                                 |
| Requirement | FR-47                                                              |
| Description | Checks functionality of character movement along the z-axis (up).  |

| ID: ST-DB4  | Test Type: System Test (Defender Boss)                               |
|:------------|:---------------------------------------------------------------------|
| Test Name   | MovesAlongZAxis_Down                                                 |
| Requirement | FR-47                                                                |
| Description | Checks functionality of character movement along the z-axis (down).  |

| ID: ST-DB5  | Test Type: System Test (Defender Boss)                               |
|:------------|:---------------------------------------------------------------------|
| Test Name   | PerformBasicAttack                                                   |
| Requirement | FR-48                                                                |
| Description | Checks functionality of boss basic attack, and that a basic attack is performed when space is pressed. |

| ID: ST-DB6  | Test Type: System Test (Defender Boss)                           |
|:------------|:-----------------------------------------------------------------|
| Test Name   | PerformSkill_1                                                   |
| Requirement | FR-49                                                            |
| Description | Checks functionality of boss skill casting for key 1, and when 1 is pressed, equipped skill is performed. |

| ID: ST-DB7  | Test Type: System Test (Defender Boss)                           |
|:------------|:-----------------------------------------------------------------|
| Test Name   | PerformSkill_2                                                   |
| Requirement | FR-49                                                            |
| Description | Checks functionality of boss skill casting for key 2, and when 2 is pressed, equipped skill is performed. |

### Win Condition

| ID: ST-W1   | Test Type: System Test (Win Condition)                           |
|:------------|:-----------------------------------------------------------------|
| Test Name   | DefenderWin_AttackersLostAllLives                                |
| Requirement | FR-59                                                            |
| Description | Checks that the game ends with defender's victory when attackers lose all their lives. |

| ID: ST-W2   | Test Type: System Test (Win Condition)                           |
|:------------|:-----------------------------------------------------------------|
| Test Name   | DefenderWin_AttackersRunOutOfTime                                |
| Requirement | FR-60                                                            |
| Description | Checks that the game ends with defender's victory when attackers do not reach the floor objective within the time limit. |

| ID: ST-W3   | Test Type: System Test (Win Condition)                           |
|:------------|:-----------------------------------------------------------------|
| Test Name   | AttackersWin_AttackersDefeatBoss                                 |
| Requirement | FR-61                                                            |
| Description | Checks that the game ends with attacker's victory when attackers clear all stages. |