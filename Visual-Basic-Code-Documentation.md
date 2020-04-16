# File inside /src 
## DeploymentController
### HandleDeploymentInput()
Handles user input for the Deployment phase of the game.
Involves selecting the ships, deploying ships, changing the direction
of the ships to add, randomising deployment, end then ending
deployment
### DoDeployClick()
The user has clicked somewhere on the screen, check if its is a deployment and deploy
the current ship if that is the case.
If the click is in the grid it deploys to the selected location
with the indicated direction
### DrawDeployment()
Draws the deployment screen showing the field and the ships that the player can deploy.
### GetShipMouseIsOver()
Gets the ship that the mouse is currently over in the selection panel.

## DiscoveryController
### HandleDiscoveryInput()
Handles input during the discovery phase of the game.
### DoAttack()
Attack the location that the mouse if over.
### DrawDiscovery()
Draws the game during the attack phase.

## EndingGameController
### DrawEndOfGame()
Draw the end of the game screen, shows the win/lose state
### HandleEndOfGameInput()
Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.

## GameController
### CurrentState()
Returns the current state of the game, indicating which screen is currently being used
### HumanPlayer()
Returns the human player
### ComputerPlayer() 
Returns the computer player.
### StartGame()
Starts a new game.
### EndGame()
Stops listening to the old game once a new game is started
### GridChanged()
Listens to the game grids for any changes and redraws the screen when the grids change
### AttackCompleted()
Listens for attacks to be completed.
### EndDeployment()
Completes the deployment phase of the game and switches to the battle mode (Discovering state)
### Attack()
Gets the player to attack the indicated row and column.
### AIAttack()
Gets the AI to attack.
### CheckAttackResult()
Checks the results of the attack and switches to Ending the Game if the result was game over.
### HandleUserInput()
Handles the user SwinGame.
### DrawScreen()
Draws the current state of the game to the screen.
### AddNewState()
Move the game to a new state. The current state is maintained
### SwitchState()
End the current state and add in the new state.
### EndCurrentState()
Ends the current state, returning to the prior state
### SetDifficulty()
Sets the difficulty for the next level of the game.

## GameLogic
### Main()
Opens a new Graphics Window

## GameResources
### GameFont()
Gets a Font Loaded in the Resources
### GameImage()
Gets an Image loaded in the Resources
### GameSound()
Gets an sound loaded in the Resources
### GameMusic()
Gets the music loaded in the Resources
### LoadResources()
The Resources Class stores all of the Games Media Resources, such as Images, Fonts Sounds, Music. 

## GameState
The GameStates represent the state of the Battleships gameplay.
This is used to control the actions and view displayed to the player.

## HighScoreController
### HighScoreController
Controls displaying and collecting high score data.
### Structure Score : Implements IComparable
The score structure is used to keep the name and score of the top players together.
### CompareTo()
Allows scores to be compared to facilitate sorting
### LoadScores()
Loads the scores from the highscores text file.
### SaveScores()
Saves the scores back to the highscores text file.
### DrawHighScores()
Draws the high scores to the screen.
### HandleHighScoreInput()
Handles the user input during the top score screen.
### ReadHighScore()
Read the user's name for their highsSwinGame.
### SaveScores()
Saves the scores back to the highscores text file.
### DrawHighScores()
Draws the high scores to the screen.
### HandleHighScoreInput()
Handles the user input during the top score screen.
### ReadHighScore()
Read the user's name for their highsSwinGame.

## Menu Controller 
### Module MenuController
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
### HandleMainMenuInput()
Handles the processing of user input when the main menu is showing
### HandleSetupMenuInput()
Handles the processing of user input when the main menu is showing
### HandleGameMenuInput()
Handle input in the game menu.
### HandleMenuInput()
Handles input for the specified menu.
### DrawMainMenu()
Draws the main menu to the screen.
### DrawGameMenu()
Draws the Game menu to the screen
### DrawSettings()
Draws the settings menu to the screen.
### DrawButtons()
Draw the buttons associated with a top-level menu.
### IsMouseOverButton()
Determined if the mouse is over one of the button in the main menu.
### PerformMenuAction()
A button has been clicked, perform the associated action.
### PerformMainMenuAction()
The main menu was clicked, perform the button's action.
### PerformSetupMenuAction()
The setup menu was clicked, perform the button's action.
### PerformGameMenuAction()
The game menu was clicked, perform the button's action.

## UtilityFunction
### Module UtilityFunctions
This includes a number of utility methods for drawing and interacting with the Mouse.
### IsMouseInRectangle
Determines if the mouse is in a given rectangle.
### DrawField
Draws a large field using the grid and the indicated player's ships.
### DrawSmallField
Draws a small field, showing the attacks made and the locations of the player's ships
### DrawCustomField
Draws the player's grid and ships.
### Message()
The message to display
### DrawMessage()
Draws the message to the screen
### DrawBackground()
Draws the background for the current state of the game

# File inside /src/model

## AIHardPlayer
### GenerateCoords()
GenerateCoords will call upon the right methods to generate the appropriate shooting coordinates
### TargetCoords()
TargetCoords is used when a ship has been hit and it will try and destroy this ship
### SearchCoords()
SearchCoords will randomly generate shots within the grid as long as it's not hit that tile already
### ProcessShot()
ProcessShot is able to process each shot that is made and call the right methods belonging to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location
### ProcessDestroy()
ProcessDetroy is able to process the destroyed ships targets and remove _LastHit targets. It will also call RemoveShotsAround to remove targets that it was going to shoot at
### RemoveShotsAround()
RemoveShotsAround will remove targets that belong to the destroyed ship by checking if the source of the targets belongs to the destroyed ship. If they don't put them on a new stack. Then clear the targets stack and move all the targets that still need to be shot at back onto the targets stack
### ProcessHit()
ProcessHit gets the last hit location coordinates and will ask AddTarget to create targets around that location by calling the method four times each time with a new location around the last hit location. It will then set the state of the AI and if it's not Searching or targetingShip then start ReOrderTargets.
### ReOrderTargets()
ReOrderTargets will optimise the targeting by re-order in the stack that the targets are in. By putting the most important targets at the top they are the ones that will be shot at first.
### MoveToTopOfStack()
MoveToTopOfStack will re-order the stack by checking the coordinates of each target If they have the right column or row values it will be moved to the _Match stack else put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack back on the _Targets stack, these will be at the bottom making them less important. The move all the targets from the _Match stack on the _Targets stack, these will be on the top and will therefor be shot at first
### AddTarget()
AddTarget will add the targets it will shoot onto a stack

## AIMediumPlayer
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

## AIPlayer
The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

## AttackResult
AttackResult gives the result after a shot has been made.

## BattleShipGame
The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
### AttackCompletedHandler()
The attack delegate type is used to send notifications of the end of an attack by a player or the AI.
### AddDeployedPlayer()
AddDeployedPlayer adds both players and will make sure that the AI player deploys all ships
### CompleteDeployment()
Assigns each player the other's grid as the enemy grid. This allows each player to examine the details visible on the other's sea grid.
### Shoot()
The shoot will swap between players and check if a player has been killed. It also allows the current player to hit on the enemy grid.

## ISeaGrid
### HitTile()
Mark the indicated tile as shot.

## Player
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.
### Game()
Returns the game that the player is part of.
### Enemy()
Sets the grid of the enemy player
### EnemyGrid()
The EnemyGrid is a ISeaGrid because you shouldn't be allowed to see the enemies ships
### PlayerGrid()
The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen
### ReadyToDeploy()
ReadyToDeploy returns true if all ships are deployed
### GetShipEnumerator()
Makes it possible to enumerate over the ships the player
### Shoot()
Shoot at a given row/column

## SeaGrid
The SeaGrid is the grid upon which the ships are deployed.
### Item()
Show the tile view
### AllDeployed()
AllDeployed checks if all the ships are deployed
### MoveShip()
MoveShips allows for ships to be placed on the seagrid
### AddShip()
AddShip add a ship to the SeaGrid
### HitTile()
HitTile hits a tile at a row/col, and whatever tile has been hit, a result will be displayed.

## SeaGridAdapter
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
### MyGrid_Changed()
MyGrid_Changed causes the grid to be redrawn by raising a changed event
### HitTile()
HitTile calls upon _MyGrid to hit a tile at the row, col

##Ship
### AddTile()
Add tile adds the ship tile
### Remove()
Remove clears the tile back to a sea tile
### Deployed()
Record that the ship is now deployed.

## Tile
Tile knows its location on the grid, if it is a ship and if it has been shot before
### Shot()
Has the tile been shot?
### Row()
The row of the tile in the grid
### Ship()
Ship allows for a tile to check if there is ship and add a ship to a tile
### ClearShip()
Clearship will remove the ship from the tile
### Shoot()
Shoot allows a tile to be shot at, and if the tile has been hit before it will give an error