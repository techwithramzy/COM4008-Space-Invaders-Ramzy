# COM4008 Space Invaders - Improved Version (Ramzy)

This repository contains my individual improved version of the group Space Invaders game developed for COM4008 Programming Concepts (Coursework 2).

Following tutor feedback, I focused on improving the visual presentation, sound effects and overall gameplay experience while retaining the original core game mechanics.

My improvements include updated player graphics, redesigned barriers, a star-filled background, sound effects, explosion animations and visual damage feedback.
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

## How to play
- Destroy all the aliens before they reach the bottom.
- You have 3 lives. You lose one each time an alien bullet hits you.
- The barriers protect you but get chipped away when bullets hit them.
- The aliens speed up as there are fewer of them.

## What I added
| Change | What it looks like | How it works |
|---|---|---|
| Player image | The white block is now a pixel-art ship | `player.png` is loaded and drawn over the same hitbox, so collisions are unchanged |
| Barrier shapes | Bunker shapes with an arch at the bottom, evenly spaced | `BARRIER_SHAPE` is a grid of `#` and `.`. A small block is made for every `#`, and blocks break when hit |
| Background | A field of small stars | 80 random positions are made once and drawn each frame |
| Sounds | Shoot, alien destroyed, player hit, game over, win | `pygame.mixer.Sound` files from the `sounds` folder. If a file is missing the game still runs |
| Explosion effect | An orange and yellow ring where an alien is destroyed | A ring is stored in a list and grows each frame until it is removed |
| Hit effect | A red border flashes when the player is hit | A counter is set to 10 on a hit and the border is drawn until it reaches 0 |

## What I did not change
Player speed, lives, bullet speeds, shooting delay, the alien speed formula and the win and lose rules are all the same as the group game.

## Files
| File | Purpose |
|---|---|
| `Space Invaders Simple Improved.py` | The game code |
| `player.png` | Player ship image |
| `alien1.png`, `alien2.png`, `alien3.png` | Alien images from the group game |
| `sounds/` | The five sound effects (`.wav`) |

## Notes
- The player ship image and the sound effects were made with the help of AI, as allowed in the brief. I changed the game code myself and can explain each part.
- The base game was built by our group (Hussain: aliens, Ramzy: combat and collisions, Remi: barriers). This version is my own individual work on top of it.
