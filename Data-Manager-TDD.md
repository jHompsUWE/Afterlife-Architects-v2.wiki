### Data Manager

# DataManager Singleton Class Documentation

## Overview

The DataManager singleton class provides access to the main DirectX components and data structures used throughout the application. The purpose of this class is to have a centralized location for managing these components and making them accessible from different parts of the codebase. This documentation will cover the class definition, usage, and code examples.

## Class Definition

The DataManager class is defined in the DataManager.hpp file, which should be included in any file that requires access to the DirectX components or data structures managed by the DataManager.

### Class Members

The DataManager class contains the following private member variables:

- `float aspect_ratio`: The aspect ratio of the window (width / height).
- `HWND* main_window`: Pointer to the main window handle.
- `std::pair<int*, int*> window_res`: Pair of pointers to the window width and height in pixels.
- `GameData* game_data`: Pointer to the GameData instance.
- `DrawData* draw_data`: Pointer to the DrawData instance.
- `DrawData2D* draw_data2D`: Pointer to the DrawData2D instance.
- `ID3D11Device1* d3d_device`: Pointer to the Direct3D device.
- `ID3D11DeviceContext1* d3d_context`: Pointer to the Direct3D device context.
- `IEffectFactory* effect_factory`: Pointer to the Effect Factory instance.

### Class Methods

The DataManager class provides the following public methods:

- `static DataManager& Get()`: Creates a static instance of the DataManager class and returns a reference to it.
- `static float& GetAR()`: Returns the aspect ratio.
- `static std::pair<int*, int*>& GetRES()`: Returns the pair of pointers to the window resolution (width and height).
- `static HWND* GetW()`: Returns the pointer to the main window handle.
- `static GameData* GetGD()`: Returns the pointer to the GameData instance.
- `static DrawData* GetDD()`: Returns the pointer to the DrawData instance.
- `static DrawData2D* GetDD2D()`: Returns the pointer to the DrawData2D instance.
- `static ID3D11Device1* GetD3DDevice()`: Returns the pointer to the Direct3D device.
- `static ID3D11DeviceContext1* GetD3DContext()`: Returns the pointer to the Direct3D device context.
- `static IEffectFactory* GetEF()`: Returns the pointer to the Effect Factory instance.
- `void PopulatePointers(...)`: Populates the member variables with the provided pointers. This method should be called once during the application's initialization.

## Usage

### Initialization

To initialize the DataManager, you need to call the `PopulatePointers()` method with the appropriate parameters. This should be done once during the initialization phase of your application. Here's an example of how to do this:

```cpp
// Example initialization code
float aspectRatio = static_cast<float>(windowWidth) / static_cast<float>(windowHeight);
DataManager::Get().PopulatePointers(aspectRatio, &window, &windowWidth, &windowHeight, &gameData, &drawData, &drawData2D, &d3dDevice, &d3dContext, &effectFactory);
```

### Accessing Components and Data Structures

You can access the DirectX components and data structures managed by the DataManager by calling the corresponding static getter methods. Here are some examples:

```cpp
// Get the aspect ratio
float aspectRatio = DataManager::GetAR();

// Get the window resolution
std::pair<int*, int*> resolution = DataManager::GetRES();
int windowWidth = *resolution.first;
int windowHeight =*resolution.second;

// Get the main window handle
HWND* mainWindow = DataManager::GetW();

// Get the GameData instance
GameData* gameData = DataManager::GetGD();

// Get the DrawData instance
DrawData* drawData = DataManager::GetDD();

// Get the DrawData2D instance
DrawData2D* drawData2D = DataManager::GetDD2D();

// Get the Direct3D device
ID3D11Device1* d3dDevice = DataManager::GetD3DDevice();

// Get the Direct3D device context
ID3D11DeviceContext1* d3dContext = DataManager::GetD3DContext();

// Get the Effect Factory instance
IEffectFactory* effectFactory = DataManager::GetEF();
```

## Example Usage

Consider a situation where you want to create a new DirectX object using the device and context managed by the DataManager. The following example demonstrates how to create a `SimpleMath::Vector3` object representing the camera position and update the camera's position using the `game_data` pointer:

```cpp
#include "DataManager.hpp"
#include <DirectXMath.h>
#include <SimpleMath.h>

using namespace DirectX;
using namespace DirectX::SimpleMath;

void UpdateCameraPosition()
{
    // Get the GameData instance from DataManager
    GameData* gameData = DataManager::GetGD();

    // Calculate the new camera position
    Vector3 cameraPosition = gameData->camera.GetPosition();
    cameraPosition.x += 0.1f;

    // Update the camera position in the GameData instance
    gameData->camera.SetPosition(cameraPosition);
}
```

In this example, we include the `DataManager.hpp` file and use the `DataManager::GetGD()` method to get a pointer to the `GameData` instance. Then, we calculate the new camera position and update it in the `GameData` instance.

By using the DataManager singleton, we can easily access the required data structures and components without having to pass them around as function parameters or having multiple instances of these components in the application.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Simone Farinelli