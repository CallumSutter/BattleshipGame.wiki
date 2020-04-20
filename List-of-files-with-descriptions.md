# Complete list of files with detailed descriptions of what each file is for:

\battleships\bin\Debug\Resources\animations Contains two files:

    Splash (text document) - contains the splash and explosion animation
    Startup (text document) - contains the SwinGame splash screen animation.

\battleships\bin\Debug\Resources\bundles Contains two files:

    FileDialog - images for files and folders, fonts, sound effect
    Splash - loads all of resources used by the splash screen

\battleships\bin\Debug\Resources\fonts Contains four files:

    Arial
    Cour
    Ffaccess
    Maven_pro_regular

\battleships\bin\Debug\Resources\images Contains images needed in the game:

    Deploy image
    Deploy button image
    Discover image
    Explosion image
    Main page image
    Ship deploy horizontal image
    Ship deploy vertical image
    Splash image

\battleships\bin\Debug\Resources\panels Contains text document :

    Filedialog: loads for fonts for labels before creating panels

\battleships\bin\Debug\Resources\sounds Contains different sound files used in the game:

    Error sound file
    Hit sound
    Horrordrone
    Lose
    Sink
    Watershot
    Winner

\battleships\src\Model: Contains the following files:

    AIHardPlayer.vb - Visual basic source file

AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

    AIMediumPlayer.vb - Visual basic source file

The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

    AIOption.vb - Visual basic source file

The different AI levels.

    AIPlayer.vb - Visual basic source file

The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

    AttackResult.vb - Visual basic source file

AttackResult gives the result after a shot has been made.

    BattleShipsGame.vb - Visual basic source file

The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players' ships are all deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed.

    Direction.vb - Visual basic source file

The direction the ship can be oriented.

    ISeaGrid.vb - Visual basic source file

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

    Player.vb - Visual basic source file

Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

    ResultOfAttack.vb - Visual basic source file

The result of an attack.

    SeaGrid.vb - Visual basic source file

The SeaGrid is the grid upon which the ships are deployed.

    SeaGridAdaptor.vb - Visual basic source file

The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

    Ship.vb - Visual basic source file

A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

    ShipName.vb - Visual basic source file

The names of all of the ships in the game

    Tile.vb - Visual basic source file

Tile knows its location on the grid, if it is a ship and if it has been shot before.

    TileView.vb - Visual basic source file

The values that are visible for a given tile.

\battleships\src: Contains the following files:

    DeploymentController.vb - Visual basic source file

The DeploymentController controls the players actions during the deployment phase.

    DiscoveryController.vb - Visual basic source file

The battle phase is handled by the DiscoveryController.

    EndingGameController.vb - Visual basic source file

The EndingGameController is responsible for managing the interactions at the end of a game.

    GameController.vb - Visual basic source file

The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

    GameLogic.vb - Visual basic source file

    GameResources.vb - Visual basic source file

The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

    GameState.vb - Visual basic source file

The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

    HighScoreController.vb - Visual basic source file

Controls displaying and collecting high score data.

    MenuController.vb - Visual basic source file

The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

    UtilityFunctions.vb - Visual basic source file

This includes a number of utility methods for drawing and interacting with the Mouse.