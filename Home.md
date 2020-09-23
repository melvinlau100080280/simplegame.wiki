# Team and Title Details
Team Details: 
1. * Samuel Law Yik Sen (101232095)
1. * Wong Jun Kiet (101231885)
1. * Melvin Lau Zhi Lung (100080280)

Title: Battleship

# Overview of the gameplay
Battleship is a strategy board game for 2 players. Players secretly set up their ships on their grid before the game starts.Players take turns to guess locations of other players' ships on a grid. The first player to sink all their opponent ships wins the game.
# Game screens and flow
![Game flow](https://raw.githubusercontent.com/melvinlau100080280/simplegame/master/screenflow.jpeg)
## Main Menu
![Main Menu](https://raw.githubusercontent.com/melvinlau100080280/simplegame/master/Main.png)


## Place battleships on grid
![Grid](https://raw.githubusercontent.com/melvinlau100080280/simplegame/master/Grid.png)

## Leaderboard
![Leaderboard](https://raw.githubusercontent.com/melvinlau100080280/simplegame/master/Leaderboard.png)


# User Interface
The user interface of this battleship game might differ in the future but our team has come out with some basic game design ideas and structure. The structure of the game will display in wireframe forms as follows:

## Main Menu
![Main Menu](https://user-images.githubusercontent.com/71121547/93974943-3218ae00-fda9-11ea-8780-acef7b10b610.jpg)
When the user enters the game, they will see four buttons in our game main menu. “Start Game” button to enter the gameplay itself, “Options” button to change some basic modifiable components to the UI, “Leaderboard” button to show high scores from different players, and lastly “Exit” button to exit the game. Each button comes with their own sound effects.

### Main Menu -> Start Game

As the user clicks “Start Game”, the game will prompt the user to enter their desired username for the game to be recorded to the leaderboards. There will be a field to enter username and a button to confirm it. The confirm button comes with a clear sound effect.

### Main Menu -> Start Game ->Battleship Placement

In the battleship placement page, the user gets to choose the type of ships shown above on the right and place them on the grid 10x10 on the right. The “Next” button is placed below the grid, and it will be disabled by default, it will enable after all ships are placed. Instructions of the gameplay will be placed at the bottom of the page. All ship buttons will have their own “ship” sound effect and the “Next” button will have a click sound effect.

### Main Menu -> Start Game ->Battleship Placement -> Gameplay

In the attacking phase of the game, the user's grid is on the left (with visible ship placement) and target grid on the right (blank by default, shows misses or successful hits). Users can insert coordinates into the field (as shown above). Extra statistics are shown on the right side of the field which shows successful hits called, total of missed hits and opponent’s successful hits. The user will have a green mark on the target grid for successful hit and red mark for unsuccessful hit on the coordination. If the user receives successful hits from the opponent, the user's grid will have a red mark on the coordination. Each of the interactions will have explosive sound effects. The user can quit the main menu with the “X” button on the top right.
### Main Menu -> Start Game ->Battleship Placement -> Gameplay ->Leaderboards

After completing the game with a winner, the user will be directed to the leaderboard page to show their rankings details. The exit button will redirect the user back to the main menu.
### Main Menu -> Options

The interface is simple with settings title on the left and modifiable slider on the right.
### Main Menu -> Help

The interface is simple with basic instructions and gameplay rules.
# Gameplay
This game starts with 2 players. Each player owns 2 grids. The grids are typically square, usually 10x10. 
Before the game starts, each player places their own ships on the bottom grid. Each ship must be placed either horizontally or vertically. Ships can't hang over the outer grid boundary and cannot overlap other ships. Players cannot change their ships’ position after the game starts.

Based on Milton Bradley version of the rules, the five ships are:

* Carrier, which has five holes
* Battleship, which has four holes
* Cruiser, which has three holes
* Submarine, which has three holes
* Destroyer, which has two holes

At each turn, each player takes turns firing shots by calling out the grid coordinates. If it is a hit, their opponent must announce that a ship has been hit and mark the position with a red peg. Otherwise, their opponent states that the shot was a miss and mark the position with a white peg. The player must tell their opponent when the player ship is sunk.

The first player to sink all five of their opponent's ships wins the game.

# Assets
* Images
* Sound effects

