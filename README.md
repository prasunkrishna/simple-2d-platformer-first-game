# First Game (Princess saves the world)

A 2D platformer built in **Godot 4.4** using GDScript.

## Features
- Player movement (`Move_Left`, `Move_Right`, `Jump`) with `Idle`, `run`, and `jump` animations (`CharacterBody2D` + `AnimatedSprite2D`)
- Collectible coins with a live score counter
- Patrolling slime enemies and kill zone hazards
- Platforms, background music autoload, and sound effects

## Project Structure
- `scenes/`: Main game level, player, coin, slime enemy, platform, kill zone, and music scenes
- `scripts/`: GDScript files (`player.gd`, `game_manager.gd`, `coin.gd`, `slime_enemy.gd`, `kill_zone.gd`)
- `assests/`: Sprites, fonts, music, and SFX

## How to Run
1. Install [Godot 4.4](https://godotengine.org/) or newer.
2. Open `project.godot` in Godot.
3. Press **F5** (Play).

## Credits
Starter pixel-art sprites, fonts, music, and sound effects are from the Brackeys Godot 2D Platformer tutorial asset pack.
