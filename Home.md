    Battleship Wikipedia  

![https://www.nintendo.com/content/dam/noa/en_US/games/switch/b/battleship-switch/battleship-switch-hero.jpg](https://www.nintendo.com/content/dam/noa/en_US/games/switch/b/battleship-switch/battleship-switch-hero.jpg)

**Game description:** Battleship is a 1v1 grid board game that consists of a barrier between each player with each side of the barrier containing various ships in different sizes. Each player will have to guess a specific spot on the grid to see if they have hit the other ship, once all ships have been hit and destroyed they are the winner. 


![https://compote.slate.com/images/78a6a652-bbde-4eb4-bc27-cdfa1a8c4887.jpg](https://compote.slate.com/images/78a6a652-bbde-4eb4-bc27-cdfa1a8c4887.jpg)

**Type of game:** Battleship can be classified as a mix between strategy and a guessing game, as each player will have to carefully place their ships in a formation that is most likely not to be hit. Similarly once they have managed to guess correctly and hit a ship they can then from that point strategize which direction the ship will most likely be and therefore destroy the ship effectively. 


**How to play the game:** Two players will start the game by positioning their ships wherever they like on the grid. Once all ships are in position they will take turns saying a single coordinate of the board (e.g. B3) and the opponent will then reply whether or not they have hit one of their ships or missed their ships. If a ship is hit the player will put a red peg on their vertical grid showing them that the ship has been hit. If nothing was hit a white peg will be put down representing no ship has been hit. When the opponent tells you a coordinate you will mark these shots on your horizontal grid. Once a player has sunk a ship they must state that the ship has been sunk.
  
**Winning conditions:** 
Players can win the game by hitting the enemy square of the ship. If all the ships that the player owns have sunk, the game will stop and their opponent wins the game. If every ship that both players are sunk by is in the final round, the game outcome will be tied.

![http://theswitcheffect.net/wp-content/uploads/2019/07/Battleship-2.jpg](http://theswitcheffect.net/wp-content/uploads/2019/07/Battleship-2.jpg)

**History of game:** 
This game originates as a pen and paper game and dates back to World War 1. It was reportedly invented by Clifford Von Wickler. The game became popular amongst French and Russian soldiers during the War. While most people called it Battleship, there were other names used by enthusiastic players such as “Sea Battle, L'Aero Naval, Normandie, Seeschlacht and Affonda la Flotta.” During the 1930’s, a commercial game consisting of papers with printed grids representing land and sea were being sold. It then became a popular board game which then soon spawned electronic versions, video games and applications.  Since then, the game has gone through various changes.


![https://imgproxy.geocaching.com/d48a31ef5d72787e42cd379e1899d9aff5225606?url=http%3A%2F%2Fi.imgur.com%2F8dagSvJ.jpg](https://imgproxy.geocaching.com/d48a31ef5d72787e42cd379e1899d9aff5225606?url=http%3A%2F%2Fi.imgur.com%2F8dagSvJ.jpg)


**Variations of game:**


![https://i.ytimg.com/vi/JKqEBKStFWU/maxresdefault.jpg](https://i.ytimg.com/vi/JKqEBKStFWU/maxresdefault.jpg)

The following variations of the game rules have been recorded within various versions of the game:

* In the Salvo edition, players start with 5 battleships and are given the ability to target 5 squares per turn. As they lose ships, the number of target squares per turn also goes down.

* Also in the Salvo edition, a player can attack all the specified number of squares at once.

* In another variation, the rules allow a player to choose not to announce when their ship has been sunk. This means that the attacker will have to take more shots to ensure an area is clear.

* Another variation allows players to move the location of their ship every 4th/5th turn.

* There are some variants that allow multiple players and various shapes for ships, with various restrictions in place.

**List of VB to C# conversion tools:**

Most popular:

* https://converter.telerik.com/

* https://www.developerfusion.com/tools/convert/vb-to-csharp/

Alternatives:

* https://www.carlosag.net/tools/codetranslator/

Suitable Coding Standards to follow when coding:
1. Naming conventions: Make sure to use pascal case when giving names to variables such as BattleShip and not Battleship,
as this can get quite confusing down the track. Similarly make sure to get variable names a name that is relevant to its purpose such as a health of a battle ship would be BattleShipHealth.
2. Layout conventions: Make sure to layout the code in a way that is very easy to read and understand. This can be done by either making a declaration or statement 1 per line and having space between methods and statements. This is an example of a good layout: If ( Variable 1 > variable 2)
                 {
                     Statement 1
                     Statement 2
                 }
3. Commenting conventions: Each line of comment should be started with // and should start with a capital letter and should finish with a . this is an example of a good comment:
//This method is used to do this.......
//This also allows (this) to happen....
4.Data types: Make sure to use the data type you would be using when declaring a variable and not just use var, as this can have an impact on the code and run times. For example use: Int BattleShipHealth instead of var BattleShipHealth 
(source of information: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)

# Complete list of files with detailed descriptions of what each file is for:


\battleships\bin\Debug\Resources\animations
Contains two files: 
* Splash (text document) -  contains the splash and explosion animation
* Startup (text document) -  contains the SwinGame splash screen animation. 

\battleships\bin\Debug\Resources\bundles
Contains two files: 
* FileDialog - images for files and folders, fonts, sound effect
* Splash - loads all of resources used by the splash screen

\battleships\bin\Debug\Resources\fonts
Contains four files: 
* Arial
* Cour
* Ffaccess
* Maven_pro_regular

\battleships\bin\Debug\Resources\images
Contains images needed in the game:
* Deploy image
* Deploy button image
* Discover image
* Explosion image
* Main page image
* Ship deploy horizontal image
* Ship deploy vertical image
* Splash image

\battleships\bin\Debug\Resources\panels
Contains  text document :
* Filedialog: loads for fonts for labels before creating panels

\battleships\bin\Debug\Resources\sounds
Contains  different sound files used in the game:
* Error sound file
* Hit sound
* Horrordrone
* Lose
* Sink
* Watershot
* Winner

\battleships\src\Model:
Contains the following files:

* AIHardPlayer.vb - Visual basic source file 

AIHardPlayer is a type of player. This AI will know directions of ships
when it has found 2 ship tiles and will try to destroy that ship. If that ship
is not destroyed it will shoot the other way. Ship still not destroyed, then
the AI knows it has hit multiple ships. Then will try to destroy all around tiles
 that have been hit.

* AIMediumPlayer.vb - Visual basic source file 
 
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

* AIOption.vb - Visual basic source file 

The different AI levels.

* AIPlayer.vb - Visual basic source file 

The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

* AttackResult.vb - Visual basic source file 

 AttackResult gives the result after a shot has been made.


* BattleShipsGame.vb - Visual basic source file 

The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players' ships are all deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed.


* Direction.vb - Visual basic source file 

The direction the ship can be oriented.


* ISeaGrid.vb - Visual basic source file 

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.



* Player.vb  - Visual basic source file 

Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

* ResultOfAttack.vb  - Visual basic source file 

The result of an attack.

* SeaGrid.vb  - Visual basic source file 

The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdaptor.vb  - Visual basic source file 

The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

* Ship.vb  - Visual basic source file 

A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

* ShipName.vb  - Visual basic source file 

The names of all of the ships in the game

* Tile.vb  - Visual basic source file 

Tile knows its location on the grid, if it is a ship and if it has been shot before.

* TileView.vb  - Visual basic source file 

The values that are visible for a given tile.


\battleships\src:
Contains the following files:

* DeploymentController.vb  - Visual basic source file

The DeploymentController controls the players actions during the deployment phase.
 
* DiscoveryController.vb - Visual basic source file 

The battle phase is handled by the DiscoveryController.

* EndingGameController.vb - Visual basic source file 

The EndingGameController is responsible for managing the interactions at the end of a game.

* GameController.vb - Visual basic source file 

The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

* GameLogic.vb - Visual basic source file 

* GameResources.vb  - Visual basic source file 

The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

* GameState.vb - Visual basic source file 

The GameStates represent the state of the Battleships game play.
This is used to control the actions and view displayed to the player.

* HighScoreController.vb - Visual basic source file 

Controls displaying and collecting high score data.

* MenuController.vb - Visual basic source file 

The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

* UtilityFunctions.vb - Visual basic source file

This includes a number of utility methods for drawing and interacting with the Mouse.

 













