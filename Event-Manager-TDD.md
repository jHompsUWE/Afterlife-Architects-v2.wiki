## Overview

The Event Manager is a central hub that handles the communication between different subsystems in the application through events. The Event Manager uses the Observer pattern to allow various event receivers to subscribe and unsubscribe from different types of events. This way, the system promotes loose coupling, making it more modular and easier to maintain.

In this documentation, we will be discussing the implementation details of the Event Manager, the Event class, and the EventReceiver class. We will also provide examples of how to use these classes in your application.

## Observer Pattern

The Observer pattern is a behavioral design pattern that defines a one-to-many dependency between objects. When the state of one object (the subject) changes, all of its dependent objects (the observers) are notified and updated automatically. The Event Manager uses the Observer pattern to manage the communication between different subsystems in the application.

## Event Class (Event.hpp)

The `Event` class is a container for the data related to different types of events that can occur in the application. It defines several nested structs, each representing a specific type of event, and a union that allows these structs to share the same memory. This makes events lightweight, as only the relevant data is stored for each event.

The `EventType` enum is used to differentiate between different types of events.

## EventReceiver Class (EventReceiver.hpp)

The `EventReceiver` class is an abstract base class that must be inherited by any class that wishes to receive events from the Event Manager. The `ReceiveEvents` method must be overridden to handle incoming events. The `IsCursorInsideWindow` method can be overridden to provide information about whether the mouse pointer is inside a UI window or not.

## EventManager Class (EventManager.h)

The `EventManager` is a singleton class that manages the subscription, unsubscription, and dispatching of events to the appropriate event receivers. It stores events in a list and handles their dispatching in the order they were generated. It also provides methods for generating events and managing event receivers' subscription to specific event types or all events.

## Methods

### Get

The `Get` method returns the singleton instance of the Event Manager. This method is used to access the Event Manager's methods.

```cpp
EventManager& EventManager::Get()
{
    static EventManager instance;
    return instance;
}
```

### AddEventReceiver

The `AddEventReceiver` method is used to subscribe a receiver to listen for events. This method takes two parameters:

- `priority`: A boolean value that indicates if the receiver should be added to the priority list.
- `receiver`: A pointer to the `EventReceiver` object that will receive the events.

```cpp
void EventManager::AddEventReceiver(const bool& priority, EventReceiver* receiver)
{
    Get().AddReceiver(priority, receiver);
}
```

### RemoveEventReceiver

The `RemoveEventReceiver` method is used to unsubscribe a receiver from listening to any events. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object to be removed.

```cpp
void EventManager::RemoveEventReceiver(EventReceiver* receiver)
{
    Get().RemoveReceiver(receiver);
}
```

### IncreaseReceiverPrioritySt

The `IncreaseReceiverPrioritySt` method is used to increase the priority of a receiver. Receivers with higher priority will receive events before receivers with lower priority. This method takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be increased.

```cpp
void EventManager::IncreaseReceiverPrioritySt(EventReceiver* receiver)
{
    Get().IncreaseReceiverPriority(receiver);
}
```

### DecreaseReceiverPrioritySt

The `DecreaseReceiverPrioritySt` method is used to decrease the priority of a receiver. Receivers with lower priority will receive events after receivers with higher priority. This method takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be decreased.

```cpp
void EventManager::DecreaseReceiverPrioritySt(EventReceiver* receiver)
{
    Get().DecreaseReceiverPriority(receiver);
}
```

### GetEventListSt

The `GetEventListSt` method returns a reference to the list of events stored in the Event Manager. This method can be used to inspect or modify the list of events.

```cpp
std::vector<Event>& EventManager::GetEventListSt()
{
    return Get().event_list;
}
```

### FlushEventListSt

The `FlushEventListSt` method clears the list of events stored in the Event Manager. This can be useful when you need to reset the state of the Event Manager.

```cpp
void EventManager::FlushEventListSt()
{
    Get().event_list.clear();
}
```

### IsCursorInsideUi

The `IsCursorInsideUi` method returns a boolean value indicating whether the cursor is inside a UI window.

```cpp
const bool& EventManager::IsCursorInsideUi()
{
    return Get().inside_ui;
}
```

### LateUpdate

The `LateUpdate` method is called during the update phase of the application to check if the cursor is inside any UI elements. It updates the `inside_ui` flag accordingly.

```cpp
void EventManager::LateUpdate()
{
    // Implementation details...
}
```

### DispatchEvents

The `DispatchEvents` method is responsible for routing events to their respective receivers. It performs type checking to ensure that only the receivers that have subscribed to a specific event type receive the corresponding events.

```cpp
void EventManager::DispatchEvents()
{
    // Implementation details...
}
```

### AddReceiver

The `AddReceiver` method is used to subscribe a receiver to every event type available. It takes two parameters:

- `priority`: A boolean value that indicates if the receiver should be added to the priority list.
- `receiver`: A pointer to the `EventReceiver` object that will receive the events.

```cpp
void EventManager::AddReceiver(const bool& priority, EventReceiver* receiver)
{
    // Implementation details...
}
```

### RemoveReceiver

The `RemoveReceiver` method is used to fully unsubscribe a receiver from listening to any events. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object to be removed.

```cpp
void EventManager::RemoveReceiver(EventReceiver* receiver)
{
    // Implementation details...
}
```

### IncreaseReceiverPriority

The `IncreaseReceiverPriority` method is used to move the specified receiver to the front of the receivers queue, effectively increasing its priority. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be increased.

```cpp
void EventManager::IncreaseReceiverPriority(EventReceiver* receiver)
{
    // Implementation details...
}
```

### DecreaseReceiverPriority

The `DecreaseReceiverPriority` method is used to move the specified receiver to the back of the receivers queue, effectively decreasing its priority. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be decreased.

```cpp
void EventManager::DecreaseReceiverPriority(EventReceiver* receiver)
{
    // Implementation details...
}
```

## Example Usage

Here is an example of how to use the Event Manager to add and remove event receivers:

```cpp
#include "EventManager.h"

class MyReceiver : public EventReceiver
{
    // Implementation of MyReceiver...
};

int main()
{
    // Create a new receiver object
    MyReceiver* myReceiver = new MyReceiver();

    // Add the receiver to the Event Manager with priority
    EventManager::AddEventReceiver(true, myReceiver);

    // Remove the receiver from the Event Manager
    EventManager::RemoveEventReceiver(myReceiver);

    // Clean up
    delete myReceiver;

    return 0;
}
```

This example demonstrates how to add a receiver with priority, meaning it will receive events before non-priority receivers. The receiver is then removed from the Event Manager when it is no longer needed.

In conclusion, the Event Manager provides a flexible and efficient way to manage event-driven communication between different parts of an application. By understanding how to use its methods, developers can create responsive and interactive applications that are easy to maintain and extend.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Simone Farinelli