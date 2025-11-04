## Input Management

This documeent provides an overview of the input management system used in Saint Aveline.

This document is for developers adding new modules to the game where player input needs to be handled. This document will describe the architecture of the input management system, and a set of best practices for using it.

### Architecture

The singleton `InputManager` class is responsible for handling all player input in the game. It listens for input events from various sources (keyboard, mouse, gamepad) and dispatches them to the appropriate game systems.