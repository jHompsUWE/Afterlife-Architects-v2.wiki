### Reincarnation

Docs here

This system was build to allow souls to be reincarnated back to the planet that will utilize different files and functions to create this system. This has been split into 2 different sections with the karma station and karma anchor files.

There are 2 different karma stations that can be placed. These will cost different amounts and they will have different capacities for the number of souls that they can hold at one time. Once the structure is destroyed, the capacity of those stations will reset to 0 and the souls in the station will be deleted. The karma station will use the [Building System](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Building-System-TDD), [Audio System](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Audio-System-TDD) and [Economy](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki/Economy-TDD) files as when the building is placed. A sound will play and money will be taken off the currency depending on the station bought.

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

The tick function will update every few seconds so the number of souls in a random zone will increase every few seconds until the capacity is reached.

The karma anchor works in a similar way as it also uses a tick function but instead the souls will decrease from the zones as they have been reincarnated back to the planet. This will mean the soul amount that is reincarnated will be taken off the population total.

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

This structure cannot be replaced or destroyed as the karma anchor is randomly generated when the game is started. 

To allow this system to function properly. Karma tracks would need to be created between the two structures. The karma track uses the economy system as it costs money to place the track and keep it in the game. 
Once a karma track is placed. It will detect if the track is connected to both karma structures and then set the track to active, so the souls can be reincarnated back to the planet. 

    switch (zone_type)
	    {
	    case KarmaAnchor:
		    if (!IsKarmaTrackNearby)
		    {
			    population_manager->IncrementZonePopulation(plane, zone_type, false);
		    }
		    break;

	    case KarmaStation_T1:
	    case KarmaStation_T2:
		    if (!IsKarmaTrackNearby)
		    {
			    population_manager->IncrementZoneCapacity(plane, zone_type, true);
		    }
		    break;

	    case KarmaTrack:
		    economy_manager->PurchaseStructure(5);
		    tilemap[tile_pos.x][tile_pos.z]->SetZoneType(zone_type);
		    total_karma_tracks++;
		    economy_manager->SetTotalKarmaTracks(total_karma_tracks);
		    break;

	    default:
		    break;
	    }
[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Sebastien Llewellyn