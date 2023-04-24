# Economy System

EconomyManager is a class in a game that manages the in-game economy. It tracks the player's money and calculates money generation and loss.

The manager dictates the time required for an in-game year to pass. In which, after an in-game year has passed it will call YearUpdate(). 

The YearUpdate function calculates the how much money is supposed to be generated and used within that year. Money is generated in two methods, the first method being population gain, and the second method being generated from the existing population.

The money from the existing population is calculated by getting the total population from population manager and multiplying it by the money_per_soul variable within the economy manager. The money from population gain is calculated by getting the change in population from the last year as tracked by [prev_year_population] and multiplying it by the soul rate of the population. Soul rate can be calculated by getting the average tile population from building manager and population manager, and dividing it by the current year that the player is on.

    // Road upkeep cost
    money -= total_roads * cost_per_road;

    // Calculate averate tile population and population gain
    float total_capacity = pop_manager->GetTotalCapacity();
    float average_tile_population = total_capacity / total_structures;
    float previous_soul_gain = total_capacity - prev_year_population;
    prev_year_population = total_capacity;

    // Soul gain for new souls entered
    float soul_rate = average_tile_population / year;
    money += previous_soul_gain * soul_rate;

    // Soul gain for total population in buildings
    money += money_per_soul * total_capacity * (rad_prod_percent / 50);

The variables such as t_roads, s_count and such are updated through other classes when those values get changed, these functions include.

	void SetTotalRoads(int t_roads) { total_roads = t_roads; };
	void SetStructureCount(int s_count) { total_structures = s_count; };
	void IncrementMoney(float money_increase) { money += money_increase; }
	void SetMoney(float new_amount) { money = new_amount; }
	void SetRaD(float _rad) { rad_prod_percent = _rad; };

And there are the read functions:

	int GetYear() { return year; }
	float GetRaD() { return rad_prod_percent; };
	float GetMoney() { return money; }

The manager also has a PurchaseStructure function which takes in the cost of a structure and returns a boolean value indicating if the structure can be bought with the player's current money. If the player has enough money, the cost is deducted from the player's money and the function returns true, otherwise it returns false.

Overall, the EconomyManager class is responsible for managing the in-game economy, calculating and updating the player's money, and generating events based on certain conditions.


[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Made by Oscar Wilkinson