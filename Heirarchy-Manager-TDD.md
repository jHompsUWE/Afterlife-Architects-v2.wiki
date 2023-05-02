# Hierarchy Manager

The Hierarchy Manager is a class responsible for managing the windows added to the hierarchy. It takes care of window rendering, updating, ordering, and resizing. The class provides an interface for adding or removing windows from the hierarchy, moving windows to the front or back, and handling events related to window management.

## Class Overview

The main class in this system is the `HierarchyManager` class, which inherits from the `AL::EventReceiver` class. It has several public methods for managing the windows and handling events.

### Constructor and Destructor

The `HierarchyManager` constructor subscribes the Hierarchy Manager to the Event Manager. The destructor Unsubscribes it.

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
The order of the windows in the vector will determine which windows will render on top, alongside other systems.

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

This method checks each window in the hierarchy to see if the cursor is inside them. If so, it moves the window to the front, updating the hierarchy when clicked.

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

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli