# 👋 Welcome!

This is the landing page for a SDL C++ game engine and development project. This project will also be monitored and logged for future devlog production for visualisation an end-to-end showcase of what was done by tracking design choices throughout.

This wiki provides a static written form for development progress and notes rather than writing adhoc internal repository documentation. This is quite vague but allows for compiling and connecting major decisions along the road to creating a dream game.

## Overview

This project seeks to develop a 2D game using SDL and C++ for a low-level implementation from (almost) scratch. This is broken into two components: a light-weight game engine and series of increasingly complex games. This may likely transition to closed doors when completing more complex projects in the future.

### Game Engine

Game engines give a multitude of impressive computer science challenges that are interesting to address and implement personally. In most cases, all work will be done independently but for some components such as an internal ECS, then 3rd party libraries may be considered. This component of work is broken into the following parts:

- Operating system operability and hardware access
- Game loop implementation and dynamic management
- Entity-Component System (ECS) development
- Rendering and audio serving

### Game Development

Extending from the game engine, a game in of itself presents many worthwhile challenges. A series of games are proposed that will increase in difficulty over time with new features such as game-saving to a point of commercial sale.

- __Pong__: A simple implementation making use of all game engine features. Potentially extending this to a multiplayer will be considered.
- __Asteroids__: Building upon the previous game with more mathematics and physics with "open world" multiplayer.
- __Passion Project__: A larger scale game ready for commercial sale. This requires a lot of work and is the end goal of this project.