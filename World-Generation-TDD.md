## Overview

The `PlaneAssembler` class is responsible for generating 2D terrains or planes, composed of tiles with different types, such as rocks, rivers, and resurrect stations. The terrain generation is based on Perlin noise, which produces natural-looking terrains. The class is a singleton, meaning there is only one instance of this class during the runtime of the application.

## Main Methods

### PlaneAssembler::GeneratePlaneAsVector3

```cpp
static std::vector<Vector3> GeneratePlaneAsVector3(int seed = 0)
```

This method generates a plane and returns it as a `std::vector` of `Vector3`s, where `X` and `Y` are the tile coordinates and `Z` represents the tile type. This is a wrapper around the `IGeneratePlaneAsVectors` method, which does the actual work.

### PlaneAssembler::GeneratePlane

```cpp
static std::vector<std::vector<int>> GeneratePlane(int seed = 0)
```

This method generates a plane and returns it as a 2D `std::vector` of integers, where each integer represents a tile type. This is a wrapper around the `IGeneratePlane` method, which does the actual work.

## Private Methods

### PlaneAssembler::IGeneratePlaneAsVectors

```cpp
std::vector<Vector3> IGeneratePlaneAsVectors(int seed = 0)
```

This method generates a plane using the `IGeneratePlane` method and converts the resulting 2D `std::vector` of integers into a `std::vector` of `Vector3`s.

### PlaneAssembler::IGeneratePlane

```cpp
std::vector<std::vector<int>> IGeneratePlane(int seed = 0)
```

This method generates a plane by calling the `GenerateTerrain` method with the specified seed. If no seed is provided, it generates a random seed and iteratively tries to generate a valid terrain until one is found.

### PlaneAssembler::GenerateTerrain

```cpp
std::vector<std::vector<int>>* GenerateTerrain(int seed)
```

This method generates a terrain based on Perlin noise and other algorithms. It initializes the terrain map, populates it with rocks, generates rivers, adds a river border, and places resurrect stations. If the generated terrain is valid, it returns a pointer to the terrain map. Otherwise, it returns a nullptr.

#### GenerateRivers

```cpp
std::deque<Vector2> GenerateRivers(AStarPathfinding& pathfinding, std::mt19937_64& prng, int n_of_rivers)
```

The `GenerateRivers` function generates a series of rivers on the plane. The number of rivers to generate is specified by the `n_of_rivers` parameter. The function uses the AStarPathfinding object reference `pathfinding` and the Mersenne Twister 64-bit pseudo-random number generator `prng` to create the river paths.

1. The function initializes a `river_path` deque and an `all_river_points` vector to store the river paths and points, respectively.
2. For each river (`n_of_rivers`), the function generates a series of `river_points` (controlled by the `river_nodes` member variable) that will be used as waypoints for the rivers. The first point of each river is created at a random y-axis position along the left edge of the map.
3. The remaining river points are created with a slight offset from the previous point, ensuring the river curves as it progresses across the map.
4. The final point for each river is manually set to ensure it ends at the opposite side of the map (right edge).
5. The function then randomly decides if a river should be mirrored (50% chance) by swapping its x and y coordinates.
6. The AStarPathfinding algorithm is then used to connect the river points, creating a smooth path for the river.
7. If the path is not valid (i.e., pathfinding returns a nullptr), the `success` member variable is set to false, indicating a failure in the map generation.
8. If the path is valid, the river nodes are added to the `river_path` deque.
9. All river points are then added to the `all_river_points` vector.

After generating the rivers, the function returns the `river_path` deque containing the generated river paths.

### Private Member Variables

The `PlaneAssembler` class has several private member variables to store and configure the plane generation process:

1. `success` (bool): Indicates whether the plane generation process is successful.
2. `terrain_map` (std::vector<std::vector<int>>): Stores the generated terrain map.
3. `map_width` (int): The width of the generated map.
4. `map_height` (int): The height of the generated map.
5. `octaves` (int): The number of octaves for the Perlin noise algorithm.
6. `map_scale` (float): The scale of the generated map.
7. `map_filter` (float): The noise filter for the map generation.
8. `persistance` (float): The persistence value for the Perlin noise algorithm.
9. `lacunarity` (float): The lacunarity value for the Perlin noise algorithm.
10. `offset` (Vector2): The offset value for the Perlin noise algorithm.
11. `river_nodes` (int): The number of river nodes for generating the river paths.
12. `river_offset` (int): The offset between rivers.
13. `side_rivers_toggle` (bool): Determines whether secondary rivers are enabled.
14. `side_rivers` (int): The number of secondary rivers.
15. `side_river_nodes` (int): The number of nodes for secondary rivers.
16. `resurrect_station` (int): The number of resurrect stations on the map.
17. `res_seed` (int): The seed for generating the resurrect stations.

This concludes the technical design documentation for the `PlaneAssembler` class. This class provides a powerful and flexible way to generate realistic and diverse terrain maps for various applications. By combining Perlin noise, A* pathfinding, and other procedural generation techniques, it creates complex and interesting landscapes, including hills, mountains, forests, and rivers.

### Example Usage

Here's an example of how to use the `PlaneAssembler` class to generate a terrain map:

```cpp
#include "PlaneAssembler.h"

int main()
{
    // Initialize the PlaneAssembler with the desired parameters
    PlaneAssembler planeAssembler(512, 512, 6, 0.5f, 2.0f, 0.5f, 2.0f, Vector2(0, 0), 5, 4, true, 2, 3, 3, 42);

    // Generate the terrain map
    planeAssembler.GeneratePlane();

    // Check if the generation was successful
    if (planeAssembler.IsSuccess())
    {
        // Retrieve the generated terrain map
        std::vector<std::vector<int>> terrain_map = planeAssembler.GetTerrainMap();

        // Process the terrain map, e.g., render it on screen or save it as an image file
        // ...
    }
    else
    {
        // Handle the failure, e.g., log an error message or retry with different parameters
        // ...
    }

    return 0;
}
```

In this example, the `PlaneAssembler` is initialized with a specific set of parameters to generate a 512x512 terrain map. The `GeneratePlane` function is called to generate the map, and the success of the operation is checked with the `IsSuccess` function. If the generation is successful, the terrain map is retrieved using the `GetTerrainMap` function and can be further processed, such as rendering it on screen or saving it as an image file.

By adjusting the parameters of the `PlaneAssembler` constructor, you can create a wide variety of terrain maps to suit your needs. This class can be easily integrated into game engines, simulations, or other applications that require procedural terrain generation.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli