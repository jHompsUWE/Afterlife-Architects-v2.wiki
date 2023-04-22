> # Vibes System

Vibes docs here

## Vibe Tile

The vibe tile is responsible for managing individual tiles in the game world that can be affected by a "vibe" value. This vibe value changes the color of the tile. The system also includes a GetVibe function that returns the current vibe value of the tile.

The VibeTile class will have the following member functions:

- **ChangeVibe(int vibe_diff)**: Changes the vibe value of the tile by adding vibe_diff to the current value. The color of the tile is updated based on the new vibe value.
- **GetVibe()**: Returns the current vibe value of the tile.

The ChangeVibe function works as follows:

- Add the vibe_diff value to the current vibe_value.
- Calculate the new color based on the new vibe value using the colour_scaling variable.
- If the vibe value is positive, lean towards green.
- If the vibe value is negative, lean towards red.
- If the vibe value is greater than 16, clamp it to 16.
- If the vibe value is less than -16, clamp it to -16.
- Update the color of the tile using the SetColor function of the Quad object.

And in code looks like this:

	vibe_value += vibe_diff;
	// Create temporary int and colour to produce required colour
	Color new_color;
	// Make vibe value absolute
	int temp_int = vibe_value < 0 ? -vibe_value : vibe_value;
	// Scale colour down to 0,0,0
	new_color.x = (255.0f - (temp_int * colour_scaling)) / 255.0f;
	new_color.y = (255.0f - (temp_int * colour_scaling)) / 255.0f;
	new_color.z = (255.0f - (temp_int * colour_scaling)) / 255.0f;

	// If positive vibe, lean towards green
	if (vibe_value > 0)
	{
		new_color.y = 1;
	}
	// If negative vibe, lean towards red
	else if (vibe_value < 0)
	{
		new_color.x = 1;
	}
	quad->SetColor(new_color);

## Vibe Tilemap

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Oscar Wilkinson