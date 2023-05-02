## Texture Manager
The game uses a texture management system based on the flyweight design pattern to store the image assets used for the structures. The flyweight pattern is a software engineering technique that minimizes memory usage by sharing common data among multiple objects. By sharing textures between multiple game objects, the amount of memory required to store textures is reduced, thus the flyweight pattern is used in this game to reduce memory usage.

The choice of the flyweight design pattern for the texture management system has resulted in significant memory savings for the game by sharing texture data between multiple game objects. Additionally, it has reduced the game's load time since textures are already loaded into memory and reused instead of being loaded every time they are needed. Furthermore, consistent texture quality is maintained among game objects that share the same textures.

The Texture Manager is mainly used for the creation of structures within the Building Manager. The code below is an example of using the Texture Manager to create a tier 1 Bank in heaven.
```cpp
ID3D11Device* gameDevice;
StructureType type = StructureType::Bank_T1; // The structure to be built
int size = GameplaySingletons::GetStructureValues()["structureValues"]; // How many tiles this structure occupies
Vector3 structurePos; // Location of the structure in the Tilemap

TextureManageer* textureManager;
Vector2 textureDimensions = textureManager->GetSizeStructure(type, PlaneType::Heaven); // Get the dimensions of the texture
ID3D11ShaderResourceView* texture = texturemanager->GetTextureStructure(type, Heaven); // Get the texture of the structure

// The size of the texture in the 3D game world
Vector2 structureDimensions = Vector2(sqrt(2) * size, sqrt(2) * textureDimensions.y / textureDimensions.x * size);

// A value container required by the constructor of all structures
StructureData* structureData = new StructureData(gameDevice, structureDimensions, structurePos, size, texture, Heaven);

// A new bank structure
StructureSprite* bank = new StructureSprite(structureData);
```

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Elvin Nicholson