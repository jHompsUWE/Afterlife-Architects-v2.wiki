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

Here is a brief description of some of the main methods in the `EventManager` class:

### Get()

This static method returns the singleton instance of the `EventManager`.

### GenerateEventSt() and GenerateEventWithDelaySt()

These static methods generate events and optionally apply a delay before they are fired. They are templated to accept any number of payload arguments, which are passed to the `SetEventData()` method to be inserted into the event.

### AddEventReceiver() and RemoveEventReceiver()

These static methods are used to subscribe and unsubscribe an event receiver from listening to specific events or all events. They are templated to accept any number of event types as arguments.

### IncreaseReceiverPrioritySt() and DecreaseReceiverPrioritySt()

These static methods are used to increase or decrease the priority of a specific event receiver in the list of receivers. A higher priority receiver will receive events before lower priority receivers.

### LateUpdate()

This method runs the update function of the `EventManager`, which dispatches events to their respective event receivers.

### DispatchEvents()

This method routes events to each of the subscribed event receivers. It checks the event type and ensures that only the receivers that have subscribed to the specific event type receive the event.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Simone Farinelli