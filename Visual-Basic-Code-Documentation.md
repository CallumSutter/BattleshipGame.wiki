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
Draw the buttons associated with a top level menu.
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



