Code = PadelGme_3D_v6.zip
Game exe = Padel_Game.zip

PADEL GAME 3D
C++ and OpenGL 3.3

Marwan Hossam 
231005406
-------------------------------------------------------------
ABOUT THE GAME
-------------------------------------------------------------
A 3D padel match. You can play against the computer on Easy, Medium
or Hard, or play with a friend on one keyboard in split screen.
The camera sits behind the player, like a TV broadcast.
First to 3 games wins.

Features:
- Full padel rules: serving, glass walls, bounces, faults, deuce and golden point
- A computer opponent with three difficulty levels
- Split-screen 2-player mode on one keyboard
- Three venues: a packed stadium, a rooftop at sunset with black turf,
  and a sand court on the beach
- Players type in their names, which show on the scoreboard
- Choose each player's shirt colour, shirt style, shorts and hair,
  with a turning 3D preview
- A leaderboard that keeps each name's wins, saved between games
- Menu music, racket hit sounds, crowd noise, and wind or waves
  depending on the venue
- Pause menu (P), restart and return to menu

-------------------------------------------------------------
TO PLAY WITHOUT BUILDING
-------------------------------------------------------------
Open the separate "Padel Game" zip, extract it, and double-click
PadelGame.exe. No installation is needed.

-------------------------------------------------------------
CONTROLS
-------------------------------------------------------------
Menus:     arrow keys or W/S, Enter to select, Esc to go back

1 player:  W A S D to move, mouse to aim,
           Space / left click / E to hit or serve

2 players: Player 1: W A S D to move, E to hit
           Player 2: arrow keys to move, Right Ctrl to hit
           Shots go the way the player is facing.

Pause:     P or Esc

-------------------------------------------------------------
HOW IT IS MADE
-------------------------------------------------------------
- Language: C++17
- Graphics: modern OpenGL 3.3 core profile with my own GLSL shaders
  (lighting, shadows, fog, and surface patterns for turf, sand,
  water, glass and mesh)
- GLFW: opens the window and reads
