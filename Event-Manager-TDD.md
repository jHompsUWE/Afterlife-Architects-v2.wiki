## Overview

The Event Manager is a central hub that handles the communication between different subsystems in the application through events. The Event Manager uses the Observer pattern to allow various event receivers to subscribe and unsubscribe from different types of events. This way, the system promotes loose coupling, making it more modular and easier to maintain.

## Observer Pattern

The Observer pattern is a behavioral design pattern that defines a one-to-many dependency between objects. When the state of one object (the subject) changes, all of its dependent objects (the observers) are notified and updated automatically. The Event Manager uses the Observer pattern to dispatch Events.

## Event Class 

The `Event` class is a container for the data related to different types of events that can occur in the application. It defines several nested structs, each representing a specific type of event, and a union that allows these structs to share the same memory. This makes events lightweight, as only the relevant data is stored for each event.

The `EventType` enum is used to differentiate between different types of events.

## EventReceiver Class 

The `EventReceiver` class is an abstract base class that must be inherited by any class that wishes to receive events from the Event Manager. The `ReceiveEvents` method must be overridden to handle incoming events. The `IsCursorInsideWindow` method can be overridden to provide information about whether the mouse pointer is inside a UI window or not.

## EventManager Class 

The `EventManager` is a singleton class that manages the subscription, unsubscription, and dispatching of events to the appropriate event receivers. It stores events in a list and handles their dispatching in the order they were generated. It also provides methods for generating events and managing event receivers' subscription to specific event types or all events.

## Methods

### Get

The `Get` method returns the singleton instance of the Event Manager.

### AddEventReceiver

The `AddEventReceiver` method is used to subscribe a receiver to listen for events. This method takes two parameters:

- `priority`: A boolean value that indicates if the receiver should be added to the priority list.
- `receiver`: A pointer to the `EventReceiver` object that will receive the events.

### RemoveEventReceiver

The `RemoveEventReceiver` method is used to unsubscribe a receiver from listening to any events. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object to be removed.

### IncreaseReceiverPrioritySt

The `IncreaseReceiverPrioritySt` method is used to increase the priority of a receiver. Receivers with higher priority will receive events before receivers with lower priority. This method takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be increased.

### DecreaseReceiverPrioritySt

The `DecreaseReceiverPrioritySt` method is used to decrease the priority of a receiver. Receivers with lower priority will receive events after receivers with higher priority. This method takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be decreased.

### GetEventListSt

The `GetEventListSt` method returns a reference to the list of events stored in the Event Manager. This method can be used to inspect or modify the list of events.

### FlushEventListSt

The `FlushEventListSt` method clears the list of events stored in the Event Manager. This can be useful when you need to reset the state of the Event Manager.

### IsCursorInsideUi

The `IsCursorInsideUi` method returns a boolean value indicating whether the cursor is inside a UI window.

### LateUpdate

The `LateUpdate` method is called during the update phase of the game to check if the cursor is inside any UI elements. It updates the `inside_ui` flag accordingly.

### DispatchEvents

The `DispatchEvents` method is responsible for routing events to their respective receivers. It performs type checking to ensure that only the receivers that have subscribed to a specific event type receive the corresponding events.

### AddReceiver

The `AddReceiver` method is used to subscribe a receiver to every event type available. It takes two parameters:

- `priority`: A boolean value that indicates if the receiver should be added to the priority list.
- `receiver`: A pointer to the `EventReceiver` object that will receive the events.

### RemoveReceiver

The `RemoveReceiver` method is used to fully unsubscribe a receiver from listening to any events. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object to be removed.

### IncreaseReceiverPriority

The `IncreaseReceiverPriority` method is used to move the specified receiver to the front of the receivers queue, effectively increasing its priority. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be increased.

### DecreaseReceiverPriority

The `DecreaseReceiverPriority` method is used to move the specified receiver to the back of the receivers queue, effectively decreasing its priority. It takes one parameter:

- `receiver`: A pointer to the `EventReceiver` object whose priority should be decreased.

# Templated Methods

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

Please keep in mind the following example is not relevant to this codebase.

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

Please keep in mind the following example is not relevant to this codebase.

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

Please keep in mind the following example is not relevant to this codebase.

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
```

The `RemoveEventReceiver()` function is used to unsubscribe a receiver object from listening to specific event types. It takes a pointer to the `EventReceiver` object and a list of event types as template arguments. This function is static, allowing you to call it without needing an instance of `EventManager`.

```cpp
template <typename... Payload>
static void RemoveEventReceiver(EventReceiver* receiver, const Payload&... types);
```

### Example

Please keep in mind the following example is not relevant to this codebase.

```cpp
EventManager::RemoveEventReceiver(receiverObject, EventType::player_moved, EventType::player_jumped);
```

In this example, the `receiverObject` will be unsubscribed from listening to "player moved" and "player jumped" events.

## RemoveReceiver():

This private member function is called by `RemoveEventReceiver()` to remove the specified event types from the list of subscribed event types for the given `EventReceiver` object. It is a variadic template function that takes the pointer to the `EventReceiver` object, the first event type, and the rest of the event types as template arguments. This function iterates over the event types and removes the matching receiver from the priority and non-priority lists.

```cpp
template <typename T, typename... Payload>
void RemoveReceiver(EventReceiver* receiver, const T& type, const Payload&... types);
```

## SetEventData() and SetEventDataIterative()

These two functions work together to set the data for an event. The `SetEventData()` function creates an event with the specified type and delay, then calls the `SetEventDataIterative()` function to populate the event with the provided data.

### SetEventData()

```cpp
template<typename... Payload>
void SetEventData(const EventType& type, const float& delay, const Payload&... args);
```

`SetEventData()` first creates an event object with the specified type and delay and adds it to the `event_list`. Then, it calculates the `byte_offset` to access the union data in the event object. After that, it calls `SetEventDataIterative()` to start the data population process, passing the newly created event, the `byte_offset`, and the data arguments. If there is an error during the population process, a `std::length_error` exception is caught and its message is printed.

### SetEventDataIterative()

```cpp
template<typename T, typename... Payload>
void SetEventDataIterative(Event& event, size_t& byte_offset, const T& arg, const Payload&... args);
```

`SetEventDataIterative()` is a recursive function that iterates through the provided data arguments and inserts them into the event object at the appropriate `byte_offsets`. It first checks if adding the current argument would exceed the memory size of the event. If so, it throws a `std::length_error` exception, stopping the data insertion process.

Depending on the type of the current argument, it handles the data insertion differently:

1. For char arrays (strings), it checks the maximum allowed string size and copies the string to the event object, truncating any part that does not fit. It then increases the `byte_offset` by the size of the char array declaration.

```cpp
//Checks for maximum allowed string size
const size_t size = sizeof(Event::SoundEventStart::filename);
/Copies the string over to the event but cuts the part that does not fit
strncpy_s(*(char(*)[sizeof(T)])((char*)&event + byte_offset), arg, size - 1);
//Increases the byte offset by the size of the char array declaration
byte_offset += size;
```

2. For other data types, it casts the memory location offset by the `byte_offset` as a pointer of the type to be inserted and moves the data inside. If the size of the data type is less than 4 bytes, it offsets the `byte_offset` by 4 bytes (a memory cell size) to prevent memory shifting and undefined behavior. Otherwise, it offsets the `byte_offset` by the size of the data type.

```cpp
//If not a char array, cast the memory location offset by the byte_offset
//as a pointer of the type to be inserted, then move data inside
*(T*)((char*)&event + byte_offset) = arg;

if constexpr (sizeof(T) < static_cast<size_t>(4))
{
	//A boolean is a single byte, to prevent memory shifting and undefined
	//behaviour, offsets the byte offset by 4 byes, a memory cell size
	byte_offset += static_cast<size_t>(4);
}
else
{
	//Offsets the offset by the type size
	byte_offset += sizeof(arg);
}
```

Finally, if there are more data arguments to process, it calls itself recursively with the remaining data arguments.

```cpp
//Keep recurring until all the value in the data package are used
if constexpr (sizeof...(args) > 0)
{
	SetEventDataIterative(event, byte_offset, args...);
}
```

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Simone Farinelli