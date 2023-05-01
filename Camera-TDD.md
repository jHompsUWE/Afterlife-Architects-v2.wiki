## Camera System

The Afterlife game uses an orthographic camera, which renders the scene without any perspective distortion, resulting in a "flatter" looking image. In an orthographic camera, all objects in the scene are projected onto the viewing plane with parallel lines, regardless of their distance from the camera. The camera is then tilted at a specific angle to produce a projection where all three axes (x, y, and z) appear equally foreshortened, which creates a sense of depth and perspective without distorting the shapes and sizes of objects in the scene.  

This effect was achieved by using the following lines of code:
```cpp
Vector3 cameraTarget; // The point the camera is looking at
Vector3 cameraPos; // The position of the camera in the 3D game world
Vector3 cameraOffset = Vector3(-10.0f, tan(30) * (10 * sqrt(2)), -10.0f); // Used to tilt the camera at an isometric angle

float zoom; // Zoom value of the camera
float nearPlane; // Near clipping plane of the camera
float farPlane; // Far clipping plane of the camera

// Set position of camera at an offset from the target
cameraPos = cameraTarget + cameraOffset;

// Setup projection and view matrices
// Window size is 1080x720p so make projection matrix in a 3:2 ratio
Matrix projectionMatrix = XMMatrixOrthographicLH(3 * zoom, 2 * zoom, nearPlane, farPlane);
Matrix viewMatrix = XMMatrixLookAtLH(cameraPos, cameraTarget, Vector3::UnitY);
```

The camera can also translate a 2D screen position to a 3D world position. This allows the player to seamlessly interact with specific tiles within the Tilemap their mouse is on.
```cpp
OrthographicCamera* camera;
Vector3 mouseScreenPos;
float screenWidth = 1080;
float screenHeight = 720;

Vector3 worldPos = XMVector3Unproject(mouseScreenPos, // Position of the mouse on the screen
                                      0, 0, sceeenWidth, screenHeight, // Screen dimensions
                                      camera->GetNearZ(), // Near clipping plane
                                      camera->GetFarZ(), // Far clipping plane
                                      camera->GetProj(), // Projection matrix
                                      camera->GetView(), // View matrix
                                      camera->GetWorldMatrix()); // World matrix
```
However, the value of the resultant worldPos can be anywhere along the black line as seen in the figure below. Since this value is essentially random, it cannot be used to find the position of the player's click on the plane.  

<img src="https://user-images.githubusercontent.com/92233862/235548855-112302d5-6b31-401b-a562-3a336fdf37e0.png" width=70%>  

Hence, a parametric equation was used to find the position of a point along a direction at Y-axis = 0. This value of Y-axis is used because the plane exists at this level.
```cpp
OrthographicCamera* camera;
Vector3 worldPos; // Translated world position from the previous function
Vector3 cameraDirection = camera->GetDirection();

// Displacement from worldPos to Y-axis = 0 in the same direction
float d = 0 - worldPos.y / cameraDirection.y;

// Parametric equation to find X-axis and Z-axis when Y-axis = 0
Vector3 planePos; // The click position at Y-axis = 0, on the plane
planePos.x = worldPos.x + d * cameraDirection.x;
planePos.y = 0;
planePos.z = worldPos.z + d * cameraDirection.z;
```
The planePos value represents the mouse click position at Y-axis = 0, which is where the heaven and hell plane exists. This value is used by the Building System which allows the player to modify the planes using mouse movements