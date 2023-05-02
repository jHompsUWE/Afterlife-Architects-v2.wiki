# Hierarchy Manager of UI Windows

The Hierarchy Manager is a class responsible for managing the windows added to the hierarchy in a user interface system. It takes care of window rendering, updating, ordering, and resizing. The class provides an interface for adding or removing windows from the hierarchy, moving windows to the front or back, and handling events related to window management.

## Class Overview

### HierarchyManager

The main class in this system is the `HierarchyManager` class, which inherits from the `AL::EventReceiver` class. It has several public methods for managing the windows and handling events.

```cpp
class HierarchyManager : public AL::EventReceiver
{
public:
    HierarchyManager();
    ~HierarchyManager() override;

    void Update(GameData* game_data, Vector2& mouse_position) const;
    void Render(DrawData2D* draw_data) const;
    void AddToHierarchy(UIWindow* window);
    void RemoveFromHierarchy(UIWindow* window);
    void OpenCloseWindow(UIWindow* window);
    void MoveInFront(UIWindow* window);
    void MoveAllToFront() const;
    void MoveToFrontIfInside();
    void ResizeAll() const;

    bool ReceiveEvents(const AL::Event& al_event) override;

private:
    std::vector<UIWindow*> windows {};
    Vector2 mouse_pos {0, 0};
};
```

### Constructor and Destructor

The `HierarchyManager` constructor adds the current object as an event receiver for cursor interaction events. The destructor removes the event receiver.

```cpp
HierarchyManager::HierarchyManager()
{
    AL::EventManager::AddEventReceiver(true, this, AL::EventType::event_cursor_interact);
}

HierarchyManager::~HierarchyManager()
{
    AL::EventManager::RemoveEventReceiver(this);
}
```

### Update and Render

The `Update` and `Render` methods are responsible for updating and rendering all the windows in the hierarchy.

```cpp
void HierarchyManager::Update(GameData* game_data, Vector2& mouse_position) const
{
    for (const auto& window : windows)
    {
        window->update(game_data, mouse_position);
    }
}

void HierarchyManager::Render(DrawData2D* draw_data) const
{
    for (const auto& window : windows)
    {
        window->render(draw_data);
    }
}
```

### AddToHierarchy and RemoveFromHierarchy

These methods are responsible for adding and removing windows from the hierarchy.

```cpp
void HierarchyManager::AddToHierarchy(UIWindow* window)
{
    windows.emplace_back(window);
}

void HierarchyManager::RemoveFromHierarchy(UIWindow* window)
{
    windows.erase(std::remove(windows.begin(), windows.end(), window), windows.end());
}
```

### OpenCloseWindow

This method toggles the visibility of a window and moves it to the front if it is opened.

```cpp
void HierarchyManager::OpenCloseWindow(UIWindow* window)
{
    window->setVisibility(!window->getVisibility());
    MoveInFront(window);
}
```

### MoveInFront

This method moves a window to the front of the hierarchy if it is visible.

```cpp
void HierarchyManager::MoveInFront(UIWindow* window)
{
    auto it = std::find(windows.begin(), windows.end(), window);

    if(it != windows.end() && window->getVisibility())
    {
        window->MoveInFront();
        std::rotate(it, it + 1, windows.end());
    }
}
```

### MoveAllToFront

This method moves all the windows in the hierarchy to the front.

```cpp
void HierarchyManager::MoveAllToFront() const
{
    for (const auto& window : windows)
    {        window->MoveInFront();
    }
}
```

### MoveToFrontIfInside

This method checks each window in the hierarchy to see if the cursor is inside them. If so, it moves the window to the front, updating the hierarchy.

```cpp
void HierarchyManager::MoveToFrontIfInside()
{
    for (auto it = windows.rbegin(); it != windows.rend(); ++it)
    {
        if((*it)->IsCursorInsideWindow())
        {
            MoveInFront(*it);
            break;
        }
    }
}
```

### ResizeAll

This method resizes all the windows in the hierarchy based on the current screen size.

```cpp
void HierarchyManager::ResizeAll() const
{
    const auto screen_size = Vector2(*DataManager::GetRES().first, *DataManager::GetRES().second);

    for (const auto& window : windows)
    {
        window->reSize(screen_size);
    }
}
```

### ReceiveEvents

This overridden method from the `AL::EventReceiver` class is called when an event is received. If the mouse is pressed, it calls the `MoveToFrontIfInside` method.

```cpp
bool HierarchyManager::ReceiveEvents(const AL::Event& al_event)
{
    if(al_event.cursor_interact.active) MoveToFrontIfInside();
    return false;
}
```

## Example Usage

To use the `HierarchyManager` class, create an instance and add the `UIWindow` objects to the hierarchy. Then, call the `Update`, `Render`, and `ReceiveEvents` methods as needed.

```cpp
#include "HierarchyManager.h"
#include "MyWindow.h"

int main()
{
    HierarchyManager manager;
    MyWindow window1, window2;

    manager.AddToHierarchy(&window1);
    manager.AddToHierarchy(&window2);

    while (true) // Main loop
    {
        Vector2 mouse_position; // Get mouse position from input system
        GameData game_data; // Get game data from game state
        DrawData2D draw_data; // Prepare draw data for rendering

        manager.Update(&game_data, mouse_position);
        manager.Render(&draw_data);

        AL::Event al_event; // Get event from input system
        manager.ReceiveEvents(al_event);
    }

    return 0;
}
```

This example demonstrates how to create a simple application with two windows managed by the `HierarchyManager` class. The windows are added to the hierarchy, and the main loop updates, renders, and processes events for the windows.


[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli