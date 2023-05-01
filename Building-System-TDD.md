## Introduction
The Building System covers various components that supports the creation and management of both Heaven and Hell within the Afterlife game. This system is made out of various components such as:
* Tilemap
* Vibe Tilemap
* Building Manager
* Population Manager  

All of these components are part of the Building System so other systems such as the UI can interact with it easier.  

## VBQuad (Vertex Based Quad)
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
