# VB.Net Code Files in src/ 
1. **DeploymentController.vb** - Controls the player's actions during the deployment phase

2. **DiscoveryController.vb** - Handles the battle phase:
 * handles input during the discovery phase of the game 
 * draw the game during attack phase 
3. **EndingGameController.vb** - Manages the interaction at the end of a game
* handles the inputs during the end of the game
4. **GameController.vb** - Controls the game, manages user input, displays the current state of the game 
5. **GameLogic.vb** - Actually a GameMain file which opens a graphics window, loads resources, etc.
6. **GameResources.vb** - Manages all game media resources (images, audio, etc.)
7. **GameState.vb** - Controls the actions and view displayed to the player during the gameplay
8. **HighScoreController.vb** - Collects high score data (from Resources/highscores.txt) and controls the displaying (sort) of these data
9. **MenuController.vb** - Handles the drawing and user interactions from menus in game, including main menu, game menu and settings menu
10. **UtilityFunctions.vb** - utility methods for drawing and interating with the Mouse

***
# VB.Net Code files in src/Model
1. **AIHardPlayer.vb** - Defines difficulty level - Hard level
2. **AIMediumPlayer.vb** - Defines difficulty level - Medium level
3. **AIOption.vb** - Displays a list of options for difficulty level and the their descriptions
4. **AIPlayer.vb** - Difficulty level - Easy level 
5. **AttackResult.vb** - Gives result after a shot has been made 
6. **BattleShipsGame.vb** - Controls most of the game: 
* Add 2 players into the game while making sure their ships are all deployed
* Allows players to shoot and swap turn between players
* Check if players are destroyed
7. **Direction.vb** - Manage the direction of the ships (up/down or left/right)
8. **ISeaGrid.vb** - Defines the read-only grid where players attack their opponent's ships
9. **Player.vb** - Handles the player's gameplay (displaying and updating player's ISeaGrid)
10. **ResultOfAttack.vb** - Returns result of an attack
11. **SeaGrid.vb** - The grid on which the ships are deployed 
12. **SeaGridAdapter.vb** - Redraws (changes) the sea grid view as the game processes
13. **Ship.vb** - A class of a ship object, defining its name, size, no. hits taken, its status (e.g. detroyed, deployed, etc.), etc.
14. **ShipName.vb** - Contains name of all ships in the game
15. **Tile.vb** - A class of a tile, defining a tile's characteristics and behaviours
16. **TileView.vb** - Manages and controls the values that are visible for a given tile
