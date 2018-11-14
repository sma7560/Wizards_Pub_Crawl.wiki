**Prepared by:** Natural 1 Games

**Team Members:** Ethan Chan, Simon Ma, Susan Yuen, Thien Trandinh, Zihao Chen

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

<!------------------------------ 1. General Information ------------------------------->

## General Information

### Purpose
The purpose of this document is to describe the automated testing in place for the project, which include both system tests for testing user scenarios, and unit tests to test each module in the game's code. This document also serves as a reader's guide to the verification and validation of the game by guiding the reader through each automated test and how to run them.

### Testing Tools
Unity's test tools are used to develop and run the automated tests, which also utilizes the NUnit framework for unit testing.

### Test Methodology
The tests in place are all automated, and are meant to be run during and after the development of the game in order to verify and validate the game's behaviour. The automation of the tests allow the developers to focus more on developing rather than manually running a test case after every change, ultimately improving efficiency and productivity. In addition, the tests also provide guidance on how the game should behave and what the developer must further implement to fulfill the test requirements. As such, these tests are written based off of both the functional and non-functional requirements listed in the [Requirements Document](https://github.com/lawlbit/GameNamePlaceHolder/wiki/Requirements-Document-(Rev-1)) to ensure that all desired game behaviour is accounted and tested for. Additionally, these tests are further broken down into unit tests and system tests.

#### Unit Test Methodology
The unit tests are written to isolate and test each function in the code, and are done so using basic NUnit tests. Therefore, unit tests are run through "Edit Mode" in Unity's built-in Test Runner, as these tests do not require an instance of the game to run.

#### System Test Methodology
The system tests are written to test user scenarios, as well as to test functionality that may require a running instance of the game. These tests can span multiple modules of code, even if they are testing a single interaction. These tests are run through "Play Mode" in Unity's built-in Test Runner, as they require an instance of the game to be launched.

### How to Run the Tests
1. Download the project from the [GitHub repository](https://github.com/lawlbit/GameNamePlaceHolder).
2. Open the project with Unity, preferably with ver. 2018.2.10f1.
3. Open the Test Runner window from "Window > General > Test Runner".
4. Select "Edit Mode" from the Test Runner and select "Run All" to run all the unit tests.
5. Select "Play Mode" from the Test Runner and select "Run All" to run all the system tests.

### Test Location
Automated test scripts are located under "Assets > Tests". The tests are further broken into two folders, where unit tests are located in the "EditModeTests" folder and system tests are located in the "PlayModeTests" folder.

<!------------------------------ 2. Unit Tests ------------------------------->

## Unit Test Description

TODO

<!------------------------------ 3. System Tests ------------------------------->

## System Test Description

### Menu

| ID: M1      | Test Type: System Test (Main Menu)                                                         |
|:------------|:-------------------------------------------------------------------------------------------|
| Requirement | FR-M1 (Functional Test)                                                                    |
| Description | Checks that the main menu is the only active menu upon initial launch of the "Menu" scene. |

| ID: M2      | Test Type: System Test (Main Menu)                                                         |
|:------------|:-------------------------------------------------------------------------------------------|
| Requirement | FR-M1 (Functional Test)                                                                    |
| Description | Checks that all buttons (Start Game, How to Play, Settings, Quit) are present and active on the main menu.  |

| ID: M3      | Test Type: System Test (Main Menu)                                                                 |
|:------------|:---------------------------------------------------------------------------------------------------|
| Requirement | FR-M1 (Functional Test)                                                                            |
| Description | Checks functionality of the Start Game button, and that it brings the user to the Start Game Menu. |

| ID: M4      | Test Type: System Test (Main Menu)                                                                   |
|:------------|:-----------------------------------------------------------------------------------------------------|
| Requirement | FR-M8 (Functional Test)                                                                              |
| Description | Checks functionality of the How to Play button, and that it brings the user to the How to Play Menu. |

| ID: M5      | Test Type: System Test (Main Menu)                                                             |
|:------------|:-----------------------------------------------------------------------------------------------|
| Requirement | FR-M5 (Functional Test)                                                                        |
| Description | Checks functionality of the Settings button, and that it brings the user to the Settings Menu. |

| ID: M6      | Test Type: System Test (Main Menu)                                    |
|:------------|:----------------------------------------------------------------------|
| Requirement | FR-M9 (Functional Test)                                               |
| Description | Checks functionality of the Quit button.                              |

| ID: M7      | Test Type: System Test (Start Game Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Requirement | FR-M2 (Functional Test)                                                                        |
| Description | Checks that all buttons (New Match, Join Match) are present and active on the Start Game Menu. |

| ID: M8      | Test Type: System Test (Start Game Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Requirement | FR-M2 (Functional Test)                                                                        |
| Description | Checks functionality of the Back button on the Start Game Menu, and that it brings the user back to the main menu. |

| ID: M9      | Test Type: System Test (Start Game Menu)                                                          |
|:------------|:--------------------------------------------------------------------------------------------------|
| Requirement | FR-M3 (Functional Test)                                                                           |
| Description | Checks functionality of the New Match button, and that it transitions the user to the next scene (pre-phase scene). |

| ID: M10     | Test Type: System Test (New Match Menu)                                                        |
|:------------|:-----------------------------------------------------------------------------------------------|
| Requirement | FR-M2 (Functional Test)                                                                        |
| Description | Checks functionality of the Back button on the New Match Menu, and that it brings the user back to the Start Game menu. |

| ID: M11     | Test Type: System Test (Start Game Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Requirement | FR-M4 (Functional Test)                                                                        |
| Description | Checks functionality of the Join Match button, and that it transitions the user to the next scene (prephase scene). |

| ID: M12     | Test Type: System Test (Join Match Menu)                                                       |
|:------------|:-----------------------------------------------------------------------------------------------|
| Requirement | FR-M2 (Functional Test)                                                                        |
| Description | Checks functionality of the Back button on the Join Match Menu, and that it brings the user back to the Start Game menu. |