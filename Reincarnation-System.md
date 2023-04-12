### Reincarnation

Docs here

This system was build to allow souls to be reincarnated back to the planet that will utilize different files and functions to create this system.

The 2 files that are created to allow this to happen are called karma station and karma anchor. These files will use the population manager to increase the zone capacity for the karma stations and to increase the zone population through the karma anchor.
This system will also use the structure sprite file that will pass the correct structure type to the file so when it is placed/ generated, the correct data is passed into the structure.
The system also uses the zone type file to check what zones are nearby when these structures are in use.

There are 2 different karma stations that can be placed. These will cost different amounts and they will have different capacities for the number of souls that they can hold at one time. Once the structure is destroyed, the capacity of those stations will reset to 0 and the souls in the station will be deleted.

The karma station will use the building manager, sound and economy manager files as when the building is placed. A sound will play and money will be taken off the currency depending on the station bought.

    StructureKarmaStation::~StructureKarmaStation()
    {
	  // Decreases the number of souls in the station when the structure is destroyed
	  population_manager->IncrementZoneCapacity(plane, zone, -station_capacity);
    }

    void StructureKarmaStation::TickStructure(GameData* game_data)
    {
	  // Function is called every few seconds
	  // Generates a number of souls that will pass into the station from each zone
	  ZoneType zone = ZoneType(rand() % 7 + 1);
	  switch (plane)
	  {
	  case Heaven:
		  population_manager->IncrementZonePopulation(Heaven, zone, station_capacity);
		  break;

	  case Hell:
		  population_manager->IncrementZonePopulation(Hell, zone, station_capacity);
		  break;
	  }
    }
This 

    void StructureKarmaAnchor::TickStructure(GameData* game_data)
    {
	  // The souls will reincarnate after passing through the anchor
	  // They will go back to the planet
	  // The soul population will decrease depending on the number of souls that pass through the anchor
	  ZoneType zone = ZoneType(rand() % 7 + 1);
	  switch (plane)
	  {
	  case Heaven:
		  population_manager->IncrementZonePopulation(Heaven, zone, -reincarnated_souls);
		  break;

	  case Hell:
		  population_manager->IncrementZonePopulation(Hell, zone, -reincarnated_souls);
		  break;
	  }
    }
This structure cannot be replaced or destroyed as the karma anchor is randomly generated when the game is started. a tick function has been created that will update every few seconds instead of every frame for the event that will happen. The
[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Sebastien Llewellyn