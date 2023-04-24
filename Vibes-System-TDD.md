# Vibes System

The vibe system is managed by a vibe tilemap which holds a 2d vector of vibe tiles.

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

![vibe_val_diag](https://user-images.githubusercontent.com/95930453/233798129-67f08bce-ce0f-44e8-a6d7-7805726aa111.png)

And in code looks like this:

	void VibeTile::ChangeVibe(int vibe_diff)
	{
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
		new_color.y = vibe_value > 0 ? 1 : new_color.y;
		// If negative vibe, lean towards red
		new_color.x = vibe_value < 0 ? 1 : new_color.x;
		quad->SetColor(new_color);
	}

## Vibe Tilemap

The vibe tilemap class is responsible for creating and managing a grid of tiles which can be used to create a 2D map with an adjustable 'vibe' system. This document outlines the functionality and design decisions made for the VibeTilemap class.

The VibeTilemap class has the following member variables:

- **std::shared_ptr<TextureManager> texture_manager:** A shared pointer to a TextureManager instance, used to retrieve the necessary textures for the VibeTiles.
- **int size: **An integer representing the size of the VibeTilemap, which is a square grid.
- **Vector3 start:** A 3D vector representing the starting position of the VibeTilemap in world space.
- **std::vector<std::vector<std::unique_ptr<VibeTile>>> vibe_tilemap:** A 2D vector of unique pointers to VibeTile instances, representing the VibeTilemap grid.

The VibeTilemap class has the following member functions:

- **void VibeChange(Vector3 tile_pos, int vibe_diff, int tile_size, int range):** A member function that changes the vibe system of the VibeTilemap at a certain position and scale. It takes in a starting position/structure origin, a delta of the vibe, the size of the area to be changed, and the range around the area to be changed.
- **std::vector<Vector3> CornerExpand(Vector3 point, int range, VibeDirection direction):** A private function used along side the VibeChange fucntion. It takes the position, range and direction of where to expand a selection of tiles.

The VibeChange() function of the VibeTilemap class changes the vibe system of the VibeTilemap at a certain position and scale. It changes the vibe system of the tiles the area occupies [1], then collects all tiles that will be affected, reaching the sides [2] then reaching the corners of the area [3]. Then loops through these collected area and changes the vibe system of each.

![diag_vibe](https://user-images.githubusercontent.com/95930453/233797228-77467c32-401f-4491-8e91-472c15f855c1.png)

The VibeChange() function is as follows:

		void VibeTilemap::VibeChange(Vector3 tile_pos, int vibe_diff, int tile_size, int range)
	{
		// Change square of area contained
		for (int x = 0; x < tile_size; x++)
		{
			for (int z = 0; z < tile_size; z++)
			{
				vibe_tilemap[tile_pos.x + x][tile_pos.z + z]->ChangeVibe(vibe_diff);
			}
		}

		// Collect a vector of positions to later check for vibe change
		std::vector<Vector3> added_positions;

		// Box to the left, right, above and below
		for (int i = 0; i < tile_size; i++)
		{
			for (int r = 0; r < range; r++)
			{
				added_positions.emplace_back(Vector3(tile_pos.x + i, 0, tile_pos.z - r - 1));
				added_positions.emplace_back(Vector3(tile_pos.x + i, 0, tile_pos.z + r + tile_size));
				added_positions.emplace_back(Vector3(tile_pos.x - r - 1, 0, tile_pos.z + i));
				added_positions.emplace_back(Vector3(tile_pos.x + r + tile_size, 0, tile_pos.z + i));
			}
		}
		if (range > 1)
		{
			// Expand for all four corners 
			std::vector<Vector3> corner_positions;
			std::vector<Vector3> corner_expand;
			corner_positions.emplace_back(Vector3(tile_pos.x + tile_size, 0, tile_pos.z + tile_size));
			corner_positions.emplace_back(Vector3(tile_pos.x - 1, 0, tile_pos.z - 1));
			corner_positions.emplace_back(Vector3(tile_pos.x - 1, 0, tile_pos.z + tile_size));
			corner_positions.emplace_back(Vector3(tile_pos.x + tile_size, 0, tile_pos.z - 1));
			for (int i = 0; i < 4; i++)
			{
				corner_expand = CornerExpand(corner_positions[i], range, VibeDirection(i));
				for (int i = 0; i < corner_expand.size(); i++)
				{
					added_positions.emplace_back(corner_expand[i]);
				}
			}
			corner_expand.clear();
		}

		// Depending on an odd or even sized structure, change the structure pivot
		Vector2 offset = Vector2(0,0);
		int range_boost = 0;
		if (tile_size % 2 == 0)
		{
			offset = Vector2(-0.5f, -0.5f);
		}
		else
		{
			range_boost = 1;
		}
		// For each added position, check if it is a valid tile
		// Get the distance of it from the centre of the structure
		// Change vibe value based on the distance
		float pos_dist;
		for (int i = 0; i < added_positions.size(); i++)
		{
			if (ValidTile(added_positions[i]))
			{
				pos_dist = abs(tile_pos.x - added_positions[i].x + (tile_size / 2)+ offset.x)  + abs(tile_pos.z - added_positions[i].z + (tile_size / 2) + offset.y);
				vibe_tilemap[added_positions[i].x][added_positions[i].z]->ChangeVibe(vibe_diff * (1 + range_boost + range - pos_dist + tile_size / 2) / range);
			}
		}
		added_positions.clear();
	}

The CornerExpand() function returns all of the tiles that would be reached. It narrows down the box that will be searched depending on the direction of influence, which is the VibeDirection. Then it will iterate through every tile in that box, if that tile is within the range stated then it is added to the list of positions and returned once all tiles are checked.

The CornerExpand() function is as follows:

	std::vector<Vector3> VibeTilemap::CornerExpand(Vector3 point, int range, VibeDirection direction)
	{
		std::vector<Vector3> temp_list;
		int min_x = -range + 1;
		int max_x = range - 1;
		int min_z = -range + 1;
		int max_z = range - 1;

		// Alter min and max pos based on direction based enum
		switch (direction)
		{
		case Vibe_Right:
			max_x = 0;
			min_z = 0;
			break;
		case Vibe_Left:
			min_x = 0;
			max_z = 0;
			break;
		case Vibe_Up:
			min_x = 0;
			min_z = 0;
			break;
		case Vibe_Down:
			max_x = 0;
			max_z = 0;
			break;
		default:
			std::cout << "Vibe error" << std::endl;
			break;
		}
		// Iteration through box of min and max x,y values
		Vector3 temp_vec;
		for (int x = min_x; x <= max_x; x++)
		{
			for (int z = min_z; z <= max_z; z++)
			{
				// If within range then add to vector of positions
				if (abs(x) + abs(z) < range - 1)
				{ 
					temp_vec = Vector3(point.x + x, 0, point.z + z);
					temp_list.emplace_back(temp_vec);
				}
			}
		}

		return temp_list;
	}

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Oscar Wilkinson