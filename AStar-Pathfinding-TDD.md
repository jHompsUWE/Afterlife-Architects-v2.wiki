# A* Pathfinding Algorithm

This wiki documentation is written for an A* Pathfinding algorithm in C++. The A* algorithm is a widely-used pathfinding and graph traversal algorithm that can find the shortest path between two points on a grid while avoiding obstacles. This particular implementation allows traversing in 4 directions (up, down, left, right) but can be expanded to 8 directions by including diagonal movements.

## Overview

The A* Pathfinding algorithm is implemented within three main components:

1. `TileNode`: A structure representing a single tile in the grid.
2. `AStarPathfinding`: A class providing the main pathfinding functionality.
3. `AStarPathfinding.cpp`: The source file containing the implementation of the AStarPathfinding class.

## TileNode Structure

The `TileNode` structure represents a single tile in the grid and contains the necessary information for the A* pathfinding algorithm. The fields included in the structure are:

- `bool is_obstacle`: Indicates whether the tile is an obstacle or not.
- `bool is_visited`: Indicates whether the tile has been visited during pathfinding.
- `float global_goal`: Stores the sum of the local goal and the heuristic distance to the destination.
- `float local_goal`: Stores the distance from the starting tile to this tile.
- `int x`: The x-coordinate of the tile.
- `int y`: The y-coordinate of the tile.
- `TileNode* tile_neighbours[4]`: An array of pointers to the neighboring tiles.
- `TileNode* parent`: A pointer to the parent tile, which is the previous tile in the path.

## AStarPathfinding Class

The `AStarPathfinding` class provides the main pathfinding functionality. It contains the following public methods:

- `bool ConstructNodeSheet(std::vector<std::vector<int>> cost_map, const int cost_value)`: Initializes the node sheet based on the provided cost map and cost value.
- `std::vector<std::pair<int,int>>* resolvePath(const std::pair<int, int> start, const std::pair<int, int> end)`: Finds the shortest path between the specified start and end points.

Additionally, the class contains the following private members:

- `static float findDistance(TileNode* tile_a, TileNode* tile_b)`: Calculates the distance between two tiles using the Pythagorean theorem.
- `std::vector<std::pair<int, int>> path`: A vector containing the path found by the algorithm.
- `std::vector<TileNode> tiles`: A vector containing all the tiles in the grid.
- `int map_x`: The width of the grid.
- `int map_y`: The height of the grid.

### ConstructNodeSheet Method

The `ConstructNodeSheet` method initializes the node sheet based on the provided cost map and cost value. It sets the `is_obstacle` field for each tile based on the cost value and initializes the neighbors for each tile. This method must be called before the `resolvePath` method can be used.

### resolvePath Method

The `resolvePath` method finds the shortest path between the specified start and end points. It first resets all the tile nodes for a new pathfinding run, and then iteratively visits the tiles with the lowest global goal, updating their local and global goals and marking them as visited. The method returns a pointer to the vector containing the path if a path is found or nullptr if no path can be found.

### findDistance Method

The `findDistance` method calculates the distance between two tiles using the Pythagorean theorem. This distance is used as the heuristic for the A* algorithm.

## AStarPathfinding.cpp

The source file `AStarPathfinding.cpp`AStarPathfinding.cpp` contains the implementation of the `AStarPathfinding` class methods described above.

### ConstructNodeSheet Method Implementation

The `ConstructNodeSheet` method begins by initializing the `map_x` and `map_y` variables based on the size of the cost map. It then iterates through the cost map, creating `TileNode` instances and setting their `is_obstacle` property based on the cost value. The method proceeds to assign neighbors for each tile, taking care not to go out of the grid boundaries. For diagonal movement, the `tile_neighbours` array would need to be resized to 8 and additional neighbor assignments should be added.

### resolvePath Method Implementation

The `resolvePath` method starts by locating the start and end tiles in the node sheet and resetting all tile nodes for a new pathfinding run. It sets the local goal and global goal of the start tile and adds it to the list of tiles to be tested. The algorithm then enters a loop where it processes tiles until the list of tiles to be tested is empty or the end tile is reached.

In each iteration, the tiles are sorted based on their global goal, and any visited tiles are removed from the list. The current tile is set as the first tile in the sorted list and marked as visited. The algorithm then iterates through the current tile's neighbors, updating their local and global goals, and adding unvisited neighbors to the list of tiles to be tested.

Once the loop ends, if the end tile has a valid parent, the method builds the path by traversing the parent pointers from the end tile to the start tile, adding each tile's coordinates to the `path` vector. If needed, the path can be reversed so it starts at the start tile and ends at the end tile. Finally, the method returns a pointer to the `path` vector if a path was found or nullptr if no path was found.

### findDistance Method Implementation

The `findDistance` method calculates the distance between two tiles using the Pythagorean theorem. It computes the distance as the square root of the sum of the squared differences of the x-coordinates and y-coordinates of the two tiles. This distance is used as the heuristic for the A* algorithm.

## Usage

To use the A* Pathfinding algorithm, follow these steps:

1. Create an instance of the `AStarPathfinding` class.
2. Call the `ConstructNodeSheet` method with the desired cost map and cost value to initialize the grid.
3. Call the `resolvePath` method with the start and end points to find the shortest path between them.

The `resolvePath` method will return a pointer to a vector of `std::pair<int, int>` containing the coordinates of the tiles in the path, or nullptr if no path was found.

## Example Usage

Here is an example of how to use the `AStarPathfinding` class to find a path in a grid:

```cpp
#include "AStarPathfinding.h"
#include <iostream>

int main() {
    // Define a 5x5 cost map with 0 representing walkable tiles and 1 representing obstacles.
    std::vector<std::vector<int>> cost_map = {
        {0, 0, 0, 0, 0},
        {0, 1, 1, 1, 0},
        {0, 0, 0, 1, 0},
        {0, 1, 0, 1, 0},
        {0, 0, 0, 0, 0}
    };

    // Create an instance of the AStarPathfinding class.
    AStarPathfinding pathfinding;

    // Initialize the grid with the cost map and a cost value of 0.
    pathfinding.ConstructNodeSheet(cost_map, 0);

    // Define the start and end points.
    std::pair<int, int> start(0, 0);
    std::pair<int, int> end(4, 4);

    // Find the shortest path between the start and end points.
    std::vector<std::pair<int, int>>* path = pathfinding.resolvePath(start, end);

    // Print the path.
    if (path != nullptr) {
        std::cout << "Path found:" << std::endl;
        for (const auto& point : *path) {
            std::cout << "(" << point.first << ", " << point.second << ")" << std::endl;
        }
    } else {
        std::cout << "No path found." << std::endl;
    }

    return 0;
}
```

In this example, a 5x5 cost map is defined with 0 representing walkable tiles and 1 representing obstacles. An instance of the `AStarPathfinding` class is created and initialized with the cost map and a cost value of 0. The start and end points are defined, and the `resolvePath` method is called to find the shortest path between them. If a path is found, the path's coordinates are printed; otherwise, a "No path found" message is displayed.

## Conclusion

This A* Pathfinding implementation provides a flexible and efficient way to find the shortest path between two points in a grid. The `AStarPathfinding` class allows users to define their own cost maps and specify a cost value to determine if a tile is an obstacle. The algorithm can be easily modified to support diagonal movement by expanding the `tile_neighbours` array and adding the appropriate neighbor assignments.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli