# Finite State Machine (FSM)

## Overview

The Finite State Machine (FSM) manages the flow between different game states: Main Menu, Level Select, Game Play, and Game Over. 
The FSM is responsible for updating, rendering, and handling events for the current game state. Each game state inherits from the `StateTemplate` interface, enabling the use of inheritance to allow the methods to be accessible via base class.

### Table of Contents

1. [Event Receiver](#event-receiver)
2. [State Template](#state-template)
3. [FSM](#fsm)
4. [Game States](#game-states)
   - [Main Menu](#main-menu)
   - [Level Select](#level-select)
   - [Game Play](#game-play)
   - [Game Over](#game-over)

## Event Receiver

The `EventReceiver` is an observer design pattern for classes that subscribes to the Event Manager to receive events. The FSM inherits and acts as a Event Receiver to dispatch the received Events to the active Game State.

## State Template

The `StateTemplate` is an interface that all game states inherit from. It contains the following pure virtual functions.

### init

This function initializes the game state and returns a boolean value indicating the success of the initialization.

### Update

The updates functions are called each frame before rendering, in the following order:

- `Update(GameData* game_data)`: This function updates the game state while passing GameData.
- `ScaledUpdate(GameData* game_data, float& scaled_dt)`: This function updates the game state while passing GameData and a scaled delta time.
- `LateUpdate(GameData* game_data)`: This function is called after all other updates have been executed, making it suitable for cleanup or other end-of-frame tasks.

### GetEvents

This function takes an Event which will be dispatched to the active game state.

### Render

Render functions are called at the end of a frame, before the window is cleared.

- `Render3D(DrawData* draw_data)`: This function renders 3D game objects and provides DrawData3D.
- `Render2D(DrawData2D* draw_data2D)`: This function renders 2D game objects and provides DrawData2D.

### Reset

This function resets the game state, returning it to its initial state.

### Resize

This function is called when the UI is resized, notifiying all the UI elements in the game state to resize accordingly.

## Implementation

The `FSM` class is the main game Finite State Machine. It inherits from `EventReceiver` and has the following functions:

### Constructor and Destructor

The constructor takes a reference to the `GameState` and initializes the `current_state`. 
It also allocates memory for each game state and subscribes the FSM to receive events.

The destructor removes the FSM from the list of event receivers.

### init

This function initializes each game state by calling its `init` function. If any game state fails to initialize, the function returns `false`.

### Update

This function is called during the game loop to update the current game state. It has the following steps:

1. Call the `Update` function of the current game state.
2. If the current game state is `gs_gameplay` and the `time_scale_factor` is greater than 0, call the `ScaledUpdate` function with the scaled delta time.
3. Call the `LateUpdate` function of the current game state.

### ReceiveEvents

This function overrides the `EventReceiver::ReceiveEvents` function. It processes the received events and passes them to the current game state. It also handles events related to resetting and resizing the game states.

### Render

These functions are responsible for rendering the elements present in the current game state:

- `Render3D(DrawData* draw_data)`: This function renders 3D game objects using the provided `draw_data`.
- `Render2D(DrawData2D* draw_data2D)`: This function renders 2D game objects using the provided `draw_data2D`.

## Game States

### Main Menu

The `MainMenu` class inherits from `StateTemplate` and represents the main menu of the game.

### Level Select

The `LevelSelect` class inherits from `StateTemplate` and represents the level selection screen in the game. 

### Game Play

The `GamePlay` class inherits from `StateTemplate` and represents the main gameplay state. This class has the most complex behavior among the game states, as it handles the gameplay logic, UI, and other game components. It also contains various game components, such as the building system, economy and population management, and UI systems.

### Game Over

The `GameOver` class inherits from `StateTemplate` and represents the game over screen.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli and Scott Knapp