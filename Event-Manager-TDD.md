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

This example demonstrates how to add a receiver with priority, meaning it will receive events before non-priority receivers. The receiver is then removed from the Event Manager when it is no longer needed.

In conclusion, the Event Manager provides a flexible and efficient way to manage event-driven communication between different parts of an application. By understanding how to use its methods, developers can create responsive and interactive applications that are easy to maintain and extend.

# Event Manager - Technical Design Documentation

The Event Manager class is designed to handle various types of events generated in a system. It allows clients to create events, add and remove event receivers, and manage event subscriptions. The class provides both static and non-static methods, making it easy to use in different contexts.

## Overview

The primary methods of the `EventManager` class include:

- `GenerateEventSt()`: Generates an event with given payload and event type.
- `GenerateEventWithDelaySt()`: Generates an event with given payload, event type, and a delay before the event is fired.
- `AddEventReceiver()`: Subscribes an event receiver to listen for specific events.
- `RemoveEventReceiver()`: Unsubscribes an event receiver from listening to specific events.
- `GenerateEvent()`: Generates an event from the data given.
- `GenerateEventWithDelay()`: Generates an event from the data given, with a delay applied.

## GenerateEventSt()

The `GenerateEventSt()` method is a static function that generates an event with the given payload and event type. The method uses the `GenerateEvent()` non-static method internally.

```cpp
template <typename... Payload>
void EventManager::GenerateEventSt(const EventType& type, const Payload&... args)
{
    Get().GenerateEvent(type, args...);
}
```

### Example

```cpp
EventManager::GenerateEventSt(EventType::player_moved, 5, 10);
```

This generates a "player moved" event with an integer payload of 5 and 10, representing the new player position.

## GenerateEventWithDelaySt()

The `GenerateEventWithDelaySt()` method is a static function that generates an event with the given payload, event type, and a delay before the event is fired. The method uses the `GenerateEventWithDelay()` non-static method internally.

```cpp
template <typename... Payload>
void EventManager::GenerateEventWithDelaySt(const EventType& type, const float& delay, const Payload&... args)
{
    Get().GenerateEventWithDelay(type, delay, args...);
}
```

### Example

```cpp
EventManager::GenerateEventWithDelaySt(EventType::player_moved, 3.0f, 5, 10);
```

This generates a "player moved" event with an integer payload of 5 and 10, representing the new player position, after a delay of 3 seconds.

## AddEventReceiver()

The `AddEventReceiver()` method is a static function that subscribes an event receiver to listen for specific events. The method takes a boolean flag `priority`, a pointer to an `EventReceiver` object, and a list of event types the receiver should listen for. The method uses the `AddReceiver()` non-static method internally.

```cpp
template <typename... Payload>
void EventManager::AddEventReceiver(const bool& priority, EventReceiver* receiver, const Payload&... types)
{
    Get().AddReceiver(priority, receiver, types...);
}
```

### Example

```cpp
MyEventReceiver receiver;
EventManager::AddEventReceiver(true, &receiver, EventType::player_moved, EventType::player_jumped);
```

This subscribes the `receiver` object to listen for "player moved" and "player jumped" events with priority.

## RemoveEventReceiver()

The `RemoveEventReceiver()` method is a static function that unsubscribes an event receiver from listening to specific events. The method takes a pointer to an `EventReceiver` object and a list of event types the receiver should stop listening for. The method uses the `RemoveReceiver()` non-static method internally.

```cpp
template <typename... Payload>
void EventManager::RemoveEventReceiver(EventReceiver RemoveEventReceiver():

The `RemoveEventReceiver()` function is used to unsubscribe a receiver object from listening to specific event types. It takes a pointer to the `EventReceiver` object and a list of event types as template arguments. This function is static, allowing you to call it without needing an instance of `EventManager`.

```cpp
template <typename... Payload>
static void RemoveEventReceiver(EventReceiver* receiver, const Payload&... types);
```

Here's an example of how to use `RemoveEventReceiver()`:

```cpp
EventManager::RemoveEventReceiver(receiverObject, EventType::player_moved, EventType::player_jumped);
```

In this example, the `receiverObject` will be unsubscribed from listening to "player moved" and "player jumped" events.

`RemoveReceiver()`:

This private member function is called by `RemoveEventReceiver()` to remove the specified event types from the list of subscribed event types for the given `EventReceiver` object. It is a variadic template function that takes the pointer to the `EventReceiver` object, the first event type, and the rest of the event types as template arguments. This function iterates over the event types and removes the matching receiver from the priority and non-priority lists.

```cpp
template <typename T, typename... Payload>
void RemoveReceiver(EventReceiver* receiver, const T& type, const Payload&... types);
```

### SetEventData() and SetEventDataIterative()

These two functions work together to set the data for an event. The `SetEventData()` function creates an event with the specified type and delay, then calls the `SetEventDataIterative()` function to populate the event with the provided data.

`SetEventData()`:

```cpp
template<typename... Payload>
void SetEventData(const EventType& type, const float& delay, const Payload&... args);
```

`SetEventDataIterative()`:

```cpp
template<typename T, typename... Payload>
void SetEventDataIterative(Event& event, size_t& byte_offset, const T& arg, const Payload&... args);
```

`SetEventData()` first creates an event object with the specified type and delay and adds it to the event list. Then, it calculates the byte offset to access the union data in the event object. After that, it calls `SetEventDataIterative()` to start the data population process.

`SetEventDataIterative()` is a recursive function that iterates through the provided data arguments and inserts them into the event object at the appropriate byte offsets. It handles different data types, such as char arrays (strings) and other types, appropriately. If the memory size of the event is about to be exceeded, it throws a `std::length_error` exception, stopping the data insertion process.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Simone Farinelli