# Team and Title Details
Team Details: 
### 1. * Samuel Law Yik Sen (101232095)
![me](https://user-images.githubusercontent.com/71066472/94519286-e6f51400-025c-11eb-9703-5cb967b245f1.png)
### Profile: 
Hi, I'm Samuel. I'm a student of Bachelor in Computer Science major in software development.
### 2. * Wong Jun Kiet (101231885)

![myimage](https://user-images.githubusercontent.com/71080872/94519523-3fc4ac80-025d-11eb-813a-fe353b7142b2.jpg)
### Profile: 
Hi, I'm Jun Kiet. I'm currently student of Computer Science major in software development and my semester is Year 1 Sem 2.
### 3. * Melvin Lau Zhi Lung (100080280)
![Melvin_portrait](https://user-images.githubusercontent.com/71121547/94460369-3569ca80-01eb-11eb-9624-d5076f2e48ae.jpg)
### Profile: 
Hi everyone, I'm Melvin and I'm a local in Kuching. I'm a student major in software development and I'm enjoy creating mini-websites during spare time. 

### Title: Battleship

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
![Start Game](https://user-images.githubusercontent.com/71121547/93978131-1f54a800-fdae-11ea-981b-62aafb75bccd.jpg)

As the user clicks “Start Game”, the game will prompt the user to enter their desired username for the game to be recorded to the leaderboards. There will be a field to enter username and a button to confirm it. The confirm button comes with a clear sound effect.

### Main Menu -> Start Game ->Battleship Placement
![Battleship Placement](https://user-images.githubusercontent.com/71121547/93978182-3398a500-fdae-11ea-81f0-543ccedecc43.jpg)

In the battleship placement page, the user gets to choose the type of ships shown above on the right and place them on the grid 10x10 on the right. The “Next” button is placed below the grid, and it will be disabled by default, it will enable after all ships are placed. Instructions of the gameplay will be placed at the bottom of the page. All ship buttons will have their own “ship” sound effect and the “Next” button will have a click sound effect.

### Main Menu -> Start Game ->Battleship Placement -> Gameplay
![Gameplay](https://user-images.githubusercontent.com/71121547/93978294-5a56db80-fdae-11ea-983c-d396c2b6f281.jpg)

In the attacking phase of the game, the user's grid is on the left (with visible ship placement) and target grid on the right (blank by default, shows misses or successful hits). Users can insert coordinates into the field (as shown above). Extra statistics are shown on the right side of the field which shows successful hits called, total of missed hits and opponent’s successful hits. The user will have a green mark on the target grid for successful hit and red mark for unsuccessful hit on the coordination. If the user receives successful hits from the opponent, the user's grid will have a red mark on the coordination. Each of the interactions will have explosive sound effects. The user can quit the main menu with the “X” button on the top right.
### Main Menu -> Start Game ->Battleship Placement -> Gameplay ->Leaderboards
![Leaderboard](https://user-images.githubusercontent.com/71121547/93978480-a4d85800-fdae-11ea-8403-182b52cced30.jpg)

After completing the game with a winner, the user will be directed to the leaderboard page to show their rankings details. The exit button will redirect the user back to the main menu.
### Main Menu -> Options
![Options](https://user-images.githubusercontent.com/71121547/93978571-c6d1da80-fdae-11ea-89e8-4b5f617f5669.jpg)

The interface is simple with settings title on the left and modifiable slider on the right.
### Main Menu -> Help
![Untitled Diagram (6)](https://user-images.githubusercontent.com/71121547/93978647-dc470480-fdae-11ea-8970-90624da64f0e.jpg)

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

