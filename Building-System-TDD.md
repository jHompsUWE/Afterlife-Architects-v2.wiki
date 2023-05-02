## Introduction
The Building System covers various components that supports the creation and management of both heaven and hell within the Afterlife game. This system is made out of various components such as:
* [VBQuad](#vbquad)
* [Tilemap](#tilemap)
* [Vibe Tilemap][(https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Vibes-System-TDD)
* [Building Manager](#building-manager)
* [Population Manager](#population-manager)
* [Building Evolution](#building-evolution)

All of these components are part of the Building System so other systems such as the UI can interact with it easier.  

## VBQuad
The VBQuad game object is responsible for rendering everything within the 3D game world: from the tiles in the tilemap to structures. As such, it is a core component of the Building System. It is a Vertex Based Quad that can display a texture and a color. The VBQuad class inherits from the VBGO class, which is part of the Scarle Engine.  

A VBQuad object can be created by giving it a pointer to ID3D11Device and its dimensions as demonstrated below:
```cpp
VBQuad* quad = nullptr;
ID3D11Device* gameDevice;
float width = 5;
float height = 5;

// Calling the constructor of the VBQuad
quad = new VBQuad(gameDevice, width, height);
```
Once it has been constructed, the textures, colors and position of the VBQuad can be changed and rendered onto the screen.
```cpp
VBQuad* quad;

// Changing the texture of quad
ID3D11ShaderResourceView* texture;
quad->SetTexture(texture);

// Changing the color of quad
Color color = Color(0, 0, 0);
quad->SetColor(color);

// Changing the position of quad
Vector3 pos = Vector3(5, 0, 5);
quad->SetPos(pos);
quad->UpdateWorldMatrix();

// Drawing the quad
DrawData* drawData;
quad->Draw(drawData);
```
The code showcased above is used throughout the entire Building System to render a 2D sprite onto a 3D world.  

## Tilemap
A Tilemap essentially the ground that a structure can be built on. It contains a 2D vector of Tiles; which is a version of the VBQuad designed specifically for the Tilemap. The main difference between a VBQuad and a Tile is its ability to take in the enum ZoneType and change its appearance and properties based on its type.  

The following ZoneTypes exists within the game:
* Void (Empty Tile)
* Green (Envy in hell, Contentment in heaven)
* Yellow (Avarice in hell, Charity in heaven)
* Orange (Gluttony in hell, Temperance in heaven)
* Brown (Sloth in hell, Diligence in heaven)
* Purple (Lust in hell, Chastity in heaven)
* Red (Wrath in hell, Peacefulness in heaven)
* Blue (Pride in hell, Humility in heaven)
* Inactive_Green
* Inactive_Yellow
* Inactive_Orange
* Inactive_Brown
* Inactive_Purple
* Inactive_Red
* Inactive_Blue
* Structure (signifies that this Tile is occupied by a structure)
* Rock (signifies that this Tile is occupied by a Rock, cannot be destroyed)
* Water (heaven, cannot be destroyed)
* Lava (hell, cannot be destroyed)
* Karma_Tracks
* Karma_Anchor (cannot be destroyed)
* Vibe (used for the Vibe system)
* Road (used to connect gates to the virtues and sins Tiles)

These ZoneTypes are used to easily identify whether a tile is occupied or not, and the Tilemap interacts differently based on the ZoneType of a Tile.  

The ZoneType of a Tile within the Tilemap can be manipulated as seen in the example below:
```cpp
Tilemap* tilemap;

// Setting the ZoneType of the a single Tile
Vector3 tilePosition = Vector3(10, 0, 10);
tilemap->SetTile(tilePosition, ZoneType::Green);
// This function will set the Tile at the given tilePosition to the Green ZoneType
// If the given tilePosition is out of bounds, the function will return False
// If the current ZoneType of the Tile cannot be replaced, the function will return False
// If there are no ZoneType::Road in a 3 tile radius around the given tilePosition, a virtues/sins ZoneType will be converted to their inactive counterpart

// Changing the ZoneType of a box area from the given starting and ending point
BuildingManager* buildingManager;
VibeTilemap* vibeTilemap;
Vector3 startPoint;
Vector3 endPoint;
tilemap->BoxFill(buildingManager, vibeTilemap, ZoneType::Red, startPoint, endPoint);
// This function will call the SetTile function on all the Tiles contained within a box area from the startPoint to the endPoint
// If there is a structure that is occupying a Tile included in the BoxFill area, this structure will be destroyed
// If a structure is destroyed, the VibeTilemap will reflect this change by reverting the effects of the destroyed structure on the Vibe system
```
In the Afterlife game, the BoxFill function is called when the player selects one of the virtues/sins ZoneType and drags the mouse over the area to be affected. The system will record the position of where the mouse is pressed and released, and use them as the starting and ending point for the BoxFill function. This function is also used whenever a structure is created by the BuildingSystem, as the Tilemap will have iterate through the Tiles to be occupied by the structure and check if they can be replaced, and replace it to the Structure ZoneType if possible.  

The Tilemap class can also find a ZoneType which occupies a 1x1 or 2x2 Tile space within itself and return the position of one of the corner. This function is used to find a valid spot for the fate structures (buildings which occupies a specific virtues/sins) when the population exceeds its capacity. An example of this function being used can be seen below:
```cpp
// Population exceeds capacity, try to create a 2x2 building
Vector3 validTile = tilemap->FindEmpty2x2TileOfType(ZoneType::Blue);
// If a valid tile is found, the function will return a Vector3 with Y = 0.
if (validTile.y == 0)
{
  // A valid tile is found
  // Create a 2x2 building on validTile
  buildingManager->CreateStructure(StructureType::Buidling_Blue_T2, validTile);
}
else
{
  // No valid tile is found, try to create a 1x1 building instead
  validTile = tilemap->FindEmpty1x1TileOfType(ZoneType::Blue);
  if (validTile.y == 0)
  {
    // A valid tile is found
    // Create a 1xx1 building on validTile
    buildingManager->CreateStructure(StructureType::Buidling_Blue_T1, validTile);
  }
}
```

## Building Manager
The Building Manager is the system responsible for the creation and destruction of all the structures within the Afterlife game. Structures within the game all inherits from a common class; the StructureSprite class. The StructureSprite inherits from a VBQuad, but is angled directly at the camera to create an fit the isometric textures of a structure with the Tilemap. Since all the structures inherit from a common class, they are able to be stored in a vector of StructureSprites within the Building Manager.  
The creation of a structure is very simple, only requiring the StructureType of the structure to be built and its position within the Tilemap.
```cpp
BuildingManager* buildingManager;

// Creating a Gate structure
Vector3 structurePos = Vector3(10, 0, 5);
buildingManager->CreateStructure(StructureType::Gate_T1, structurePos);
```
The code above will create a tier 1 Gate at the given position. The structure parameters such as its size, cost, soul generation rate and textures are handled internally by the Building Manager by retrieving the relevant information from a parsed JSON file and a texture management system. The function will also apply changes to the Vibe System based on the StructureType.  

The following structures exists within the game:
* Tier 1 and 2 of all the virtues/sins Buildings
* Tier 1 and 2 Banks
* Tier 1, 2 and 3 Gates
* Karma Anchors
* Karma Portal
* Tier 1 and 2 Karma Stations
* Karma Track
* 3 different variants of Rocks
* Tier 1 and 2 Topias
* Tier 1, 2 and 3 Training Centers  

The Building Manager can also destroy a structure on a given position by calling the following function:
```cpp
BuildingManager* buildingManager;

// Destroy structure at structurePos
Vector3 structurePos = Vector3(10, 0, 5);
buildingManager->DestroyStructure(structurePos);
```

## Population Manager
The Population Manager is responsible for tracking and managing all the souls within heaven and hell. This also includes angles for heaven, and demons for hell.  
There are 7 different types of souls within the Afterlife:
1. Green (Envy in hell, Contentment in heaven)
2. Yellow (Avarice in hell, Charity in heaven)
3. Orange (Gluttony in hell, Temperance in heaven)
4. Brown (Sloth in hell, Diligence in heaven)
5. Purple (Lust in hell, Chastity in heaven)
6. Red (Wrath in hell, Peacefulness in heaven)
7. Blue (Pride in hell, Humility in heaven)

The Population Manager exists in a singleton design pattern to provide global access, so the UI system and the structures can have an easy access to it. The number of souls and their capacity can be easily manipulated using the following function:
```cpp
// Get pointer to populationManager from singleton
PopulationManager* populationManager = GameplaySingletons::GetPopulationManager();

// Increment souls by 10 to a random virtue in heaven
int incrementVal = 10;
ZoneType zone = ZoneType(rand() % 7 + 1);
populationManager->IncrementZonePopulation(PlaneType::Heaven, zone, incrementVal);

// Decrement soul capacity of Wrath souls in hell by 10
int decrementVal = -10;
populationManager->IncrementZoneCapacity(PLaneType::Hell, ZoneType::Red, decrementVal);
```  

The Population Manager is also used to automatically create new fate buildings whenever the soul population exceeds their capacity. In the afterlife game, this functionality exists within the Building System
```cpp
// Get pointer to populationManager from singleton
PopulationManager* populationManager = GameplaySingletons::GetPopulationManager();

ZoneType type = ZoneType::Green;

if(!populationManager->GetZoneFull(PlaneType::Heaven, type))
{
  // Green soul is not full in heaven
  if(populationManager->PopulationCheck(PlaneType::Heaven, type))
  {
    // Green soul exceeds its capacity in heaven, try to create more Green buildings in Heaven to increase capacity
    if (!TryCreateHouse(PlaneType::Heaven, type))
    {
      // TryCreateHouse function returns False if no space for new structure is found
      // set Green souls to full in heaven
      populationManager->SetZoneFull(PlaneType::Heaven, type, true);
    }
  }
}
```
In the code above, GetZoneFull is used to check if there is any space to create more Green buildings in heaven. The reason why this function exist is to prevent the system from constantly calling the TryCreateHouse function, which uses the FindEmpty2x2TileOfType function from the Tilemap to try and find an empty 2x2 Green Tile, which loops through every single Tiles within the Tilemap. Hence, if the TryCreateHouse function could not find a suitable spot, it will return False and sets the Green zone in heaven to full, preventing it from being called again until more Green zones are built on the Tilemap.  

## Building Evolution
Building structures have additional functionality within them, this functionality is called evolving. 
The structures will get an efficiency value of the tile it is situated on by getting it's vibe value and research-and-development value [efficiency = (vibe+rad)/2]. Then with this efficiency value if it is above 75% it will evolve, if below 25% it will devolve. Evolving and devolving will increase or decrease the level of the building, making it hold a higher capacity, which increases the rate of money for the economy.