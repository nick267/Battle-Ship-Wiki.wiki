![](https://i5.walmartimages.com/asr/91011df7-dcff-4bef-9fef-c69ce2e3bc8b_1.8d29b21af1216e7e503dd9e4026400da.jpeg?odnHeight=560&odnWidth=560&odnBg=FFFFFF)

# Welcome to Group Five's Battle-Ship-Wiki

## Table of Contents
* [Team Details](#Team-Details)
* [Coding Standard](#Coding-Standards)
* [Overview of Gameplay](#Overview-Of-Gameplay)
* [Game Screens](#Game-Screens)
* [Game Assests](#Game-Assests)
* [User Interface](#USere-Interface)
* [List of Documents](#List-Of-Documents)
* [Team Ideas](#Team-Ideas)
* [Bugs](#Bugs)

# Team Details
<h3>Team Members</h3>
<p>Carlo Sinay 100594804 </p>
<p>Munna Deb 102004143</p>
<p>Narasimha Chuppala 102008941</p>
<p>Vivek bharwani 102222589</p>


# Coding Standards
### Different modules specified in the design document are coded in the Coding phase according to the module specification. The main goal of the coding phase is to code from the design document prepared after the design phase through a high-level language and then to unit test this code.
###  Coding standard helps in code reuse and helps to detect error easily. Some of the coding standard which we use for the project are:
### 1.limited use of global
This rule will tell which type of data can be declared as a global and the data that can’t 
 Be.
### 2. Standard headers for different modules:
For better understanding and maintenance of the code, the header of different modules should follow some standard format and information.so the standard format follow the bellow contents:
•	Name of the module
•	Date of module creation
•	Author of the module
•	Modification history
•	Synopsis of the module about what the module does
•	Different functions supported in the module along with their input output parameters
•	Global variables accessed or modified by the module
### 3. Naming conventions for local variables, global variables, constants and functions:
Some of the conventions are given bellow:
•	Meaningful and understandable variables name help anyone to understand the reason of using it.
•	It is better to avoid the use of digits in variable names.
•	The names of the function should be written in camel case starting with small letters.
•	The name of the function must describe the reason of using the function clearly and briefly.
### 4. Indentation:
Proper indentation is very important to increase the readability of the code. For making the code readable, programmers should use White spaces properly. Some of the spacing conventions are given below:
•	There must be a space after giving a comma between two function arguments.
•	Each nested block should be properly indented and spaced.
All braces should start from a new line and the code following the end of braces also start from a new line.
### 5. Error return values and exception handling conventions:
All functions that encountering an error condition should return a 0 and 1 for simplify their debugging. 
### 6. Avoid using a coding style that is too difficult to understand:
Code should be easily understandable. The complex code makes maintenance and debugging difficult and expensive.
### 7. Avoid using an identifier for multiple purposes:
Each variable should be given a descriptive and meaningful name indicating the reason behind using it. This is not possible if an identifier is used for multiple purposes and thus it can lead to confusion to the reader. 
### 8.Code should be well documented:
The code should be properly commented for understanding easily. Comments regarding the statements increase the understandability of the code.
### 9. Length of functions should not be very large:
Lengthy functions are very difficult to understand. That’s why functions should be small enough to carry out small work
### 10. Try not to use GOTO statement:
GOTO statement makes the program unstructured, thus it reduces the understandability of the program and also debugging becomes difficult.

# Overview Of Gameplay
Battleships is a strategy based game that is played between 2 players or a player and a computer. The board is a grid that is comprised of 100 squares with 1-10 going down the left side of the board and A-J across the top of the board. The players will then place 5 different ships comprising of Carrier (5 spaces), Battleship (4 spaces), Cruiser (3 spaces), Submarine (3 spaces) and the Destroyer (2 spaces). Once all the ships have been placed the players will take it in turns on guessing there the opposing players ships are. If a player hits the ship they will place a little red marker on the spot they guessed and that opposing player will place a red marker on their ship that was hit. IF the player missed all the ships the player that guessed will place a white marker on the spot they guessed so they don't guess the same spit again. this will continue until all ships have been sunk on one side (the loser) and the other player is winner

# Game Screens
### General game flow overview: The game starts up with a splash screen, and then it lands the user into the main menu. From the main menu, the user can select from several different options
#### Introduction Clip/Splash Screen
#### Main Menu
* 1 Player
* 2 Players
* High Scores
* Quit
#### In-Game
* 2 sections
     * 1 for placing ships                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
     * 1 for shooting at your enemy's ships
* The player will take turns with either the AI or another player.
* The first player to destroy all of the enemy's battleships wins!
#### Options
* Resume
* Save
* Quit
#### High Scores
* Most ships destroyed in the least amount of turns.
From the view high scores screen, the user can scroll through the credits, or quit back to the main menu.
#### Closing credit

# Game Assests
### What are assets?
* In game like battleship assets refer to images and music file being used in the game. 
* It also contains some graphic and animations that increases functionalities and makes game more interactive and real
#### **Images**
* #### Ships
* * * Submarine
* * * Cruiser
* * * Destroyer
* * * Battleship
* * * Aircraft Carries
* ## Weapons
* * * Missile
* #### Others
* * * Target Setter/ Fire Button
* * * Fire image
* * * Miss image
* * * Hit image
* * * Background image
### **Music**
* #### ships
* * * Submarine moving
* * * Cruiser moving
* * * Destroyer moving
* * * Battleship moving
* * * Aircraft Carries moving

* * * Submarine Destroy
* * * Cruiser  Destroy
* * * Destroyer  Destroy
* * * Battleship  Destroy
* * * Aircraft Carries  Destroy

* ### Weapons
* * * Submarine Fire
* * * Cruiser  Fire
* * * Destroyer  Fire
* * * Battleship  Fire
* * * Aircraft Carries  Fire
* ### Music 
* * * Main screen Music
* * * Loading screen Music
* * * High score Music
* * * Win Music
* * * Loose Music
* * * Miss hit Music
* * * Target hit Music
* * * Final wrecking Music


# User Interface
For any of the screens you have noted, describe the details. Be particular for the
in- game interaction the player does.
![Placing the ships in the war field](http://planeta42.com/logic/battleships/p42.battleships.jpg)
* The player chooses the ships and arrange them in the field on their choice they want to arrange, by dragging each ship on to the water field.
![Placing the ships on the war field](https://www.4j.com/thumb/201608/Battleships-General-Quarters.jpg)
* The war field is further divided into small square and the are in blue colour
* While placing the ships on the war field, it is indicated with yellow colour  shade
![Display the opponent field](https://www.gamesloon.com/games/screenshots/origineel/7316.jpg)
* The opponent player's field is displayed along with the actual player's field after placing our ships on to the war field
* Then the actual game starts between the players
* Our war field can be seen by us but the opponent cannot see it and vice-versa
* Each player gets chance to click on one small square field for each turn
* The square region clicked by the player turns grey in colour and will not allow to select it again.
* When the opponent square grid containing the ship is selected, it display a sort of small fire and later turns into yellow colour
![Ships during the attack](https://pics.me.me/miniclip-com-games-hot-aircraftcarrier-battleship-frigate-submarine-minesweeper-our-6488131.png)
![ships during the attack](http://www.howtogeek.com/wp-content/uploads/2010/08/battleshipsgeneralquarters08.png)
* And this go on until all the ships are crashed in any war field
* The winning person will be the one who gets all the ships wrecked at first.* 
* Later the score will be displayed.
![scores of the game](https://camo.githubusercontent.com/8aad57bc9f15911d8cd9ce073783e6cbbaa2f0e8/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031302f30382f626174746c65736869707367656e6572616c717561727465727331322e706e67)

# List Of Documents
Folder layout

 Battleship (ROOT folder)
* o	.vs
* o	Resources

            * Animations

              * This will have all the different animations of the game like 
                  *   Splash.txt
                  *Startup.txt
* Bundles
* 	
* Fonts

      * 	This will have all the different fonts for the game
* Images

             * 	This folder will host all the different images for the game like all the different boats, the explosions, the image for the winner screen and loser screen ect
* •	
* 	Panels
* •	
* 	Sounds

             * 	This folder will host all the different sounds for the game eg the start up sound and the explosion sounds
* 	Swingame.icns
* 	Swingame.ico
* 	Highscore.txt

           * 	This text file will contain all the highscore from previous games played and update to the new scores if any have pssed.
* 	Lib
* 	Src

            * 	This folder hosts all the source code for the game this is were all the actual code for the game is stored and will be kept (if this folder is deleted or corrupted the game wont work
* 	.gitgnore
* 	Readme.md
* 	Build.sh

             * 	This allows the game to be built on the system when the build.sh is run in the command line
* 	Clean.sh

                * 	This will create a clean build if the build.sh is failing 
* Contributors.txt
* 	Run.sh

             * 	This allows the game to be tun via the command line

-----
Bin 
•	Has all the backup information stored
		Debug
•	Stores the resources for the entire Game.
.dll files
•	These are the files which contain the code and information which can be used by the user more than once at the same time.
•	The advantage of this files is, we can divide them into separate file components
•	The updating of this files is easier to apply without affecting the other components 
.pdp
•	These files are basically like pdf related
•	They cannot be supported by the Adobe Document files but can be supported by the files like Adobe Photoshop
•	These files have similar data like texts, Images and forms
Tmp
•	It is an empty folder
•	It stores the temporary data in the game application
Clean – shell script
•	Helps to create a automate the process 
•	Can be considered that runs with some iterations and for , if loops
README.md
•	Here, md means MarkDown
•	Used to generate the summary of the HTML files that is displayed at the bottom of the project.

# Team Ideas
### Features and Fixes to Implement

#### Features 
* 2+ Players (Three Way or Teams)
* Special Ability concepts
* Set-up/Turn Time limit
* Amount of Battles Counted
* Different Map Sizes (smaller/larger boards)
* Custom Mouse Pointer for the Game Window
* Increase Code Efficiency

#### Bugs
* Mouse position not sync'd with ship placement on the board
* Leaderboard scores not saved upon exit
* Ship rotation buttons don't work by mouse click (have to press Right or Up keys)
* No in-game tutorial
 
# Bugs
### List of current bugs

* Buttons to move/rotate ship and to play in the setup menu are not synchronised with the mouse pointer position
* AI player always default to the HARD difficulty




