# HUNTED — Horror Game

A browser-based horror experience with a suspense-themed landing screen, atmospheric audio, image flashes, and multiple level pages.

## Features visible in the project

- Horror-themed introduction and game entry screen.
- Ambient audio and sound effects.
- Multiple level pages and level-specific JavaScript/CSS.
- Image assets and game-state/memory helper scripts.

## Project files

- index.html — game landing screen.
- game.html and level.html — game/level navigation.
- level1.html through level5.html — individual level pages.
- main.js, memory.js, and level-specific scripts — game interactions.
- images/ and audio/ — visual and sound assets.

## Run locally

This is a static browser game with no build step. Serve the repository directory:

~~~bash
python -m http.server 8000
~~~

Open http://localhost:8000.

## Status

A front-end game project. Test audio playback, level transitions, and asset paths on desktop and mobile browsers before publishing.
