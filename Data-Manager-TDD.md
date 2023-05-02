## Overview

The DataManager singleton class provides access to the main DirectX components and data structures used throughout the application. The purpose of this class is to have a centralized location for managing these components and making them accessible from different parts of the codebase.

## Class Definition

The DataManager class is defined in the DataManager.h file, which should be included in any file that requires access to the DirectX components or data structures managed by the DataManager.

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

Initialization of the Data Manager is done by calling the `PopulatePointers()` method with the appropriate parameters. This is done once at the start of  the application inside Afterlife.cpp.

Following is an example of how the method should be called to successfully initialize DataManager.

```cpp
// Example initialization code
float aspectRatio = static_cast<float>(windowWidth) / static_cast<float>(windowHeight);
DataManager::Get().PopulatePointers(aspectRatio, &window, &windowWidth, &windowHeight, &gameData, &drawData, &drawData2D, &d3dDevice, &d3dContext, &effectFactory);
```

### Accessing Components and Data Structures

Accessing the DirectX components and data structures managed by the DataManager is done by calling the corresponding static getter methods:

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

In the following scenario, a new DirectX object needs to be created using the device and context managed by the DataManager. An example is shown below to illustrate how a Vector3 inside GameData can be edited and updated using the game_data pointer.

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

    // populates the Vector3 with a position
    Vector3 _position = gameData->position;
    _position.x += 0.1f;

    // Updates the position vector
    gameData->position = _position;
}
```

In this example, the DataManager.hpp file is included, and the DataManager::GetGD() method is utilized to obtain a pointer to the GameData instance. Subsequently, the position variable inside GameData is updated.

The DataManager singleton can be utilized to facilitate access to the required data structures and components in the application without the need for passing them around as function parameters or having multiple instances of these components.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Simone Farinelli