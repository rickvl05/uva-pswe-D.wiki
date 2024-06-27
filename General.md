# Playing the game
## Introduction
T-Stax is a mulitplayer platformer game with the main mechanic being picking up objects and each other. The goal is to get to the end of each level through parkour and puzzles. Cooperation is important here so choose friends you can build on (literally)!

## Intalling
The game can be installed at: https://remcohoger.itch.io/t-stax

## Menu
Upon starting the game you will arrive at the home screen with multiple Buttons.

Tutorial: Here you are sent into a single player tutorial level. All control options are shown here to give you an idea of how to play the game and to get a feel for the game.

Settings: Here you can change the volume of both the master, music and sound effects.

Quit: This will exit the game.

Level editor: This will send you to the level editor section of the game where you can create your own levels.

Host: Here you are set as the host of a game, you are placed in the lobby level where other players can join via your IP. If there are at least 2 players you can enter the elevator to choose a level.

Join: Next to the join button there is a type field where you can enter the IP of the host. After filling it in and clicking join you will be automatically connected to the host and sent to his lobby as a new player.

# Code
## Tech Stack
The game was created in Godot, a game engine that is easy to learn for new users. In doing so, we used Godot's own code language, GDScript. The reason we chose this language over a more well-known language used for games, such as C# is that it was a greener choice for this project. This is due to GDScript being directly integrated within the game engine, which causes less overhead. In addition, GDScript is lightweight, meaning it uses less system resources. Also, the language is very similar to python and is easy to pick up for people who do not yet know the language.

# Testing
## Unit Tests
We used GUT (Godot Unit Testing) for our unit testing. GUT is a powerful testing framework designed specifically for the Godot Engine. It allows for easy creation and execution of unit tests, ensuring that our game's codebase remains reliable and maintainable. We choose GUT since it is recommended by Godot and it offers a directly integrated framework. However we found that GUT does not allow, or does not make it easy, to do integration tests. Which is why choose to have an open beta where we let the community test our game and provide them with the means to report any bugs they might have found. 

## Open beta
To make rare syncronization bugs between players testable, we've put up an open beta. With this open beta, playtesters can play T-Stax and report any bugs via our discord server. This open beta offers us to find as many bugs as possible within our code. Some bugs require a lot of specific actions to occur in sequence, or even in short time to happen, so writing unit tests for these phenomena wouldn't be feasible. Hence why we chose this open beta approach to cover the testing of our code where unit tests couldn't be written for.


