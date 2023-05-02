### World Generation

# Perlin Noise Generator

This documentation provides a detailed explanation of the Perlin Noise Generator implemented in C++. The Perlin Noise algorithm is widely used in procedural content generation, such as terrain and texture generation, due to its organic appearance and computational efficiency.

## Table of Contents

1. [Overview](#overview)
2. [Class Definition](#class-definition)
3. [Constructor](#constructor)
4. [GenerateNoise](#generatenoise)
5. [Private Functions](#private-functions)
6. [Usage Example](#usage-example)

## Overview

The Perlin Noise Generator class is designed to generate 2D Perlin Noise using a permutation table and a set of gradient vectors. The algorithm uses interpolation and a fade function to create a smooth, continuous noise.

## Class Definition

The Perlin Noise Generator class is defined as follows:

```cpp
class PerlinNoise
{
public:
    explicit PerlinNoise(unsigned int seed = 0);
    float GenerateNoise(float x, float y);

private:
    float fade(float t);
    float lerp(float a, float b, float t);
    float grad(int hash, float x, float y);

    int p[512]{};
};
```

There are two public functions:

- The constructor, `PerlinNoise(unsigned int seed = 0)`
- `GenerateNoise(float x, float y)`

The class also contains three private helper functions:

- `fade(float t)`
- `lerp(float a, float b, float t)`
- `grad(int hash, float x, float y)`

Lastly, an integer array `p` of size 512 is used to store the permutation table.

## Constructor

The constructor, `PerlinNoise(unsigned int seed = 0)`, initializes the permutation table and shuffles it based on the seed value. The seed value allows for the noise to be reproduced with the same appearance.

```cpp
explicit PerlinNoise(unsigned int seed = 0)
{
    std::iota(std::begin(p), std::end(p), 0);
    std::default_random_engine engine(seed);
    std::shuffle(std::begin(p), std::end(p), engine);
}
```

## GenerateNoise

The `GenerateNoise(float x, float y)` function calculates the noise value for the given 2D point (x, y). It first computes the integer coordinates of the grid cell containing the point and the fractional offsets within the cell. It then computes the fade curve values for the fractional offsets and selects four gradient vectors from the permutation table based on the grid cell coordinates.

```cpp
float GenerateNoise(float x, float y)
{
    ...
}
```

### Coordinate Wrapping

The function wraps the coordinates at the edge of the grid if they fall outside 255:

```cpp
int xi = (int) floor(x) & 255;
int yi = (int) floor(y) & 255;
```

### Fractional Offsets and Fade Curve Values

The fractional offsets of the point and the fade curve values are calculated:

```cpp
float xf = x - floor(x);
float yf = y - floor(y);
float u = fade(xf);
float v = fade(yf);
```

### Gradient Vector Selection

The gradient vectors for each of the four corners of a cell are determined using the permutation table:

```cpp
int aa, ab, ba, bb;
aa = p[p[xi] + yi];
ab = p[p[xi] + yi + 1];
ba = p[p[xi + 1] + yi];
bb = p[p[xi + 1] + yi + 1];
```

### Linear Interpolation and Final Noise Value

The final noise value iscomputed using linear interpolation between the gradient vectors:

```cpp
float x1, x2, y1;
x1 = lerp(grad(aa, xf, yf), grad(ba, xf - 1, yf), u);
x2 = lerp(grad(ab, xf, yf - 1), grad(bb, xf - 1, yf - 1), u);
y1 = lerp(x1, x2, v);
```

Finally, the result is scaled to be in the range from 0 to 1:

```cpp
return (y1 + 1.0) / 2.0;
```

## Private Functions

### Fade Function

The `fade(float t)` function is used to smooth interpolation between gradients. It is a 6th-degree polynomial function with zero first and second derivatives at t = 0 and t = 1, which provides smooth transitions between gradient vectors:

```cpp
float fade(float t)
{
    return t * t * t * (t * (t * 6 - 15) + 10);
}
```

### Linear Interpolation

The `lerp(float a, float b, float t)` function performs linear interpolation between two values `a` and `b` using a value `t` that ranges from 0 to 1:

```cpp
float lerp(float a, float b, float t)
{
    return a + t * (b - a);
}
```

### Gradient Vector

The `grad(int hash, float x, float y)` function returns a random gradient vector based on a hash value. It calculates the gradient vector using bitwise operations to increase computational efficiency:

```cpp
float grad(int hash, float x, float y)
{
    int h = hash & 15;
    float u = h < 8 ? x : y;
    float v = h < 4 ? y : h == 12 || h == 14 ? x : 0;
    return ((h & 1) == 0 ? u : -u) + ((h & 2) == 0 ? v : -v);
}
```

## Usage Example

To use the Perlin Noise Generator, create an instance of the `PerlinNoise` class and call the `GenerateNoise` function with the desired x and y coordinates:

```cpp
#include "PerlinNoise.h"

int main()
{
    PerlinNoise perlinNoise(42); // Create a PerlinNoise instance with seed value 42
    float x = 0.5;
    float y = 0.8;
    float noiseValue = perlinNoise.GenerateNoise(x, y); // Get the noise value at (0.5, 0.8)
    std::cout << "Noise value: " << noiseValue << std::endl;

    return 0;
}
```

This will output a noise value for the given coordinates (0.5, 0.8). By using the Perlin Noise Generator, you can generate organic-looking patterns for various applications, such as terrain and texture generation.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Simone Farinelli