# Input Manager

The Input Manager is responsible for handling input from various devices such as the keyboard, mouse, and gamepad. This module takes care of processing the input states, mapping the inputs to appropriate actions, and generating events based on the input.

## Table of Contents

1. [Controller Support](#controller-support)
2. [Binding Inputs to Actions](#binding-inputs-to-actions)
3. [Changes for the _ARCADE Build](#changes-for-the-_arcade-build)
4. [Code Examples](#code-examples)

## Controller Support

The Input Manager supports gamepad input through the `PollGamepad()` function. It checks if the gamepad is connected and maps the gamepad's inputs to the appropriate actions. It also applies a dead zone to the thumbsticks and triggers to prevent unintended actions. The system automatically switches between mouse and gamepad input depending on the last input device used.

### Dead Zone

A dead zone is applied to the controller's thumbsticks and triggers to prevent accidental input. If the thumbstick or trigger's input value is within the dead zone, it is considered to be 0. This helps to eliminate any noise in the input and ensures smooth transitions between input states.

```cpp
thumb_l.x = thumb_l.x > dead_zone || thumb_l.x < -dead_zone ? thumb_l.x : 0;
thumb_l.y = thumb_l.y > dead_zone || thumb_l.y < -dead_zone ? thumb_l.y : 0;

thumb_r.x = thumb_r.x > dead_zone || thumb_r.x < -dead_zone ? thumb_r.x : 0;
thumb_r.y = thumb_r.y > dead_zone || thumb_r.y < -dead_zone ? thumb_r.y : 0;

triggers.x = triggers.x > dead_zone || triggers.x < -dead_zone ? triggers.x : 0;
triggers.y = triggers.y > dead_zone || triggers.y < -dead_zone ? triggers.y : 0;
```

### Controller and Mouse Switching

The Input Manager keeps track of the last input device used (mouse or controller) through the `controller_active` boolean variable. It automatically updates this variable based on the input source and switches between mouse and controller input accordingly. This allows seamless switching between input devices without any manual intervention.

```cpp
// Check if mouse position has changed
if (prev_mouse_pos != mouse_pos)
{
    prev_mouse_pos = mouse_pos;
    cursor_pos = mouse_pos;

    controller_active = false;
}

// Check if the controller pointer has been moved
if (controller_pos != prev_controller_pos)
{
    prev_controller_pos = controller_pos;
    cursor_pos = controller_pos;

    controller_active = true;
}
```

## Binding Inputs to Actions

The Input Manager binds inputs from various devices to specific actions through the `MapEntryToEvent()` function. It takes three arguments: the input state, the action, and a boolean indicating whether the action should be repeated every frame. The function maps input states to actions and generates events based on the input states.

### Keyboard Input

Keyboard input is handled in the `PollKeyboard()` function. Key states are checked and mapped to specific actions using the `MapEntryToEvent()` function. The example below shows how the keyboard input for camera movement is mapped to corresponding actions:

```cpp
MapEntryToEvent(keyboard.W, Input::camera_up, true);
MapEntryToEvent(keyboard.S, Input::camera_down, true);
MapEntryToEvent(keyboard.A, Input::camera_left, true);
MapEntryToEvent(keyboard.D, Input::camera_right, true);
```

### Mouse Input

Mouse input is handled in the `PollMouse()` function. Mouse states, such as button clicks and scroll wheel movement,are also handled within this function. Mouse states, such as button clicks and scroll wheel movement, are passed as arguments to the `PollMouse` function. The following code snippet demonstrates how mouse clicks are mapped to actions:

```cpp
void InputManager::PollMouse(Mouse::State mouse)
{
#ifndef _ARCADE
    // Creates event for mouse scroll if necessary
    MouseScrollToEvent(mouse);

    // Maps mouse_pos to the mouse state pos
    mouse_pos = { mouse.x, mouse.y };

    // Do not map keybindings if controller is being used 
    if (controller_active) return;

    // Map mouse keys here
    MapEntryToEvent(mouse.leftButton, Cursor::button_input1);
    MapEntryToEvent(mouse.rightButton, Cursor::button_input2);
    MapEntryToEvent(mouse.middleButton, Cursor::button_input3);
#endif
}
```

The `PollGamepad` function handles gamepad inputs, such as thumbsticks, triggers, and shoulder buttons. When the gamepad is connected, the function checks the state of the gamepad and maps the input to corresponding actions:

```cpp
void InputManager::PollGamepad(GamePad::State gamepad)
{
    // ... Check if gamepad is connected and handle input axes ...

    // Do not map specific controller keybindings if mouse is active
    if (!controller_active) return;

    // Cursor interaction 
    if (triggers.x > 0.8f || triggers.y > 0.8f)
    {
        MapEntryToEvent(true, Cursor::button_input1);
    }
    else
    {
        MapEntryToEvent(false, Cursor::button_input1);
    }

    // Camera zoom
    MapEntryToEvent(gamepad.IsLeftShoulderPressed(), Cursor::Action::scroll_down);
    MapEntryToEvent(gamepad.IsRightShoulderPressed(), Cursor::Action::scroll_up);
}
```

In the `_ARCADE` build, some key bindings are adjusted to accommodate the arcade machine's controls. For example, the cursor movement is mapped to the arrow keys, and the camera movement is mapped to different keys:

```cpp
#ifdef _ARCADE
    // Key Bindings for the arcade machine

    // Camera
    MapEntryToEvent(keyboard.R, Input::camera_up, true);
    MapEntryToEvent(keyboard.F, Input::camera_down, true);
    MapEntryToEvent(keyboard.D, Input::camera_left, true);
    MapEntryToEvent(keyboard.G, Input::camera_right, true);

    // Zoom
    MapEntryToEvent(keyboard.A, Cursor::Action::scroll_up);
    MapEntryToEvent(keyboard.W, Cursor::Action::scroll_down);

    // Movement of cursor
    if (keyboard.Up) cursor_pos.y -= speed;
    if (keyboard.Down) cursor_pos.y += speed;
    if (keyboard.Left) cursor_pos.x -= speed;
    if (keyboard.Right) cursor_pos.x += speed;

    // Cursor click
    MapEntryToEvent(keyboard.LeftShift, Cursor::button_input1);

#else
    // Camera
    MapEntryToEvent(keyboard.W, Input::camera_up, true);
    MapEntryToEvent(keyboard.S, Input::camera_down, true);
    MapEntryToEvent(keyboard.A, Input::camera_left, true);
    MapEntryToEvent(keyboard.D, Input::camera_right, true);
#endif
```

The `UpdateCursorPos` function is responsible for updating the cursor position based on the input device (mouse or gamepad) that was last used. If the mouse position changes, the function sets the `controller_active` flag to `false`, indicating that the mouse is the active input device. If the gamepad thumbstick is moved, the function sets the `controller_active` flag to `true`, indicating that the gamepad is the active input device. The cursor position is then updated accordingly:

```cpp
void InputManager::UpdateCursorPos()
{
    // Save the previous cursor position
    prev_cursor_pos = cursor_pos;

    // Update the cursor position based on the active input device
    if (controller_active)
    {
        // Update the cursor position based on gamepad thumbstick input
        cursor_pos.x += thumbsticks.x * speed;
        cursor_pos.y += thumbsticks.y * speed;
    }
    else
    {
        // Update the cursor position based on mouse input
        cursor_pos = mouse_pos;
    }

    // Clamp the cursor position to stay within the screen bounds
    cursor_pos.x = std::clamp(cursor_pos.x, 0.0f, static_cast<float>(screen_width));
    cursor_pos.y = std::clamp(cursor_pos.y, 0.0f, static_cast<float>(screen_height));
}
```

Finally, the `InputManager` class provides functions to query the state of input events. These functions can be called from the game logic to perform actions based on the player's input. For example, the following function checks if an action is being performed:

```cpp
bool InputManager::IsActionInProgress(Cursor::Action action) const
{
    return current_events.find(action) != current_events.end();
}
```

Another function returns the change in cursor position since the last frame:

```cpp
Vector2 InputManager::GetCursorDelta() const
{
    return cursor_pos - prev_cursor_pos;
}
```

By implementing these functions, the `InputManager` class serves as an abstraction layer for handling user inputs, making it easier for other game components to interact with the player's input without needing to manage the low-level details of device-specific input handling.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli