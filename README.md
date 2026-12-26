# LifeIn2D

A first-person 3D puzzle game that runs in the browser, built with p5.js and WebGL as a submission for GameDev.tv Game Jam 2023.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![p5.js](https://img.shields.io/badge/p5.js-WebGL-ED225D?logo=p5dotjs&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)

> **Origin.** This repository is a copy of [GameVitaFragments/LifeIn2D](https://github.com/GameVitaFragments/LifeIn2D), made by students from IIIT Bhopal. Credit for the game belongs to that team; see its commit history for the individual authors.

## Gameplay

Explore two connected maps, talk to the ghost, collect items into your inventory and solve the puzzle to finish.

> Do not interact with the ghost until you are sure of the answer. If you get stuck, reload the page.

| Action | Control |
|---|---|
| Move | `W` `A` `S` `D` or arrow keys |
| Look | Mouse |
| Interact | `F` |
| Confirm | `Enter` |

## Features

- First-person camera with collision detection (axis-aligned bounding boxes)
- Maps loaded from CSV files, with teleporters between them
- OBJ models, inventory and dialogue system
- Drag-and-drop element board
- Custom GLSL shaders and background music

## Run locally

Assets are loaded over HTTP, so serve the folder rather than opening `index.html` directly.

```bash
git clone https://github.com/pradeep02712/LifeIn2D.git
cd LifeIn2D
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser with WebGL support.

## Project layout

```text
index.html    Entry page
sketch.js     Setup, game state and render loop
classes/      Player, camera, map, inventory, dialogue, items, teleporter, sound
Shaders/      GLSL shaders
assets/       Maps, models, sprites, textures, audio, fonts
lib/          p5.js and p5.sound
```

## License

GPL-3.0. See [LICENSE](LICENSE).
