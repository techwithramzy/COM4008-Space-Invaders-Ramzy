# COM4008 Space Invaders - Improved Version (Ramzy)

This is my individual improved version of the group Space Invaders game for COM4008 Programming Concepts (Coursework 2).

After the tutor feedback, I focused on improving the visual presentation and sound effects while keeping the original game rules. My changes are a new player ship image, redesigned barriers, a star background, sound effects, explosion rings and a red border when the player is hit.

Repository: https://github.com/techwithramzy/COM4008-Space-Invaders-Ramzy

## How to run
1. Install Python 3 and PyGame: `pip install pygame`
2. Download all the files and keep them together in one folder. The game needs the `.py` file, the `.png` images and the `sounds` folder in the same place.
3. Run: `python "Space Invaders Simple Improved.py"`

## Controls
| Key | What it does |
|---|---|
| LEFT / RIGHT arrows | Move the player |
| SPACE | Shoot |
| R | Restart after game over or a win |

## What I added
| Change | What it looks like | How it works |
|---|---|---|
| Player image | The white block is now a pixel-art ship | `player.png` is drawn over the same hitbox, so collisions are unchanged |
| Barrier shapes | Bunker shapes with an arch, evenly spaced | `BARRIER_SHAPE` is a grid of `#` and `.`. A small block is made for every `#`, and blocks break when hit |
| Background | Small stars | 80 random positions are made once and drawn each frame |
| Sounds | Shoot, alien hit, player hit, game over, win | `pygame.mixer.Sound` files from the `sounds` folder. If a file is missing the game still runs |
| Explosion effect | Orange and yellow rings where an alien is destroyed | Each ring is stored in a list as [x, y, radius]. The radius grows by 3 each frame and it is removed when it passes 50 |
| Hit effect | Red border flashes when the player is hit | A counter called `hit_flash` is set to 10 on a hit. The border is drawn while it is above 0 and it goes down by 1 each frame |

## What I did not change
Player speed, lives, bullet speeds, shooting delay, the alien speed formula and the win and lose rules are the same as the group game.

## Testing
| Test | Result |
|---|---|
| Shoot an alien: score goes up, explosion rings appear | Pass |
| Get hit by an alien bullet: lose a life, red border flashes | Pass |
| Lose all 3 lives: GAME OVER screen | Pass |
| Destroy every alien: YOU WIN screen | Pass |
| Bullets damage the barrier blocks | Pass |
| Press R after the game ends: game restarts | Pass |

Screenshots are in the `Screenshots` folder of the repository and in my report.

## Process
- Worked on the branch `feature/improved-game` and added the files in small commits.
- Merged the game changes with pull request #1.
- Added the written report and screenshots in pull request #2.

## Use of AI
The brief allows AI use. I used AI to help make the ship image and the sound files and to help plan which small changes to make. I made the code changes in my own copy, tested them, and I can explain each part.

## Group game credits
The base game was built by our group (Hussain: aliens, Ramzy: combat and collisions, Remi: barriers). This improved version is my own individual work on top of it.
