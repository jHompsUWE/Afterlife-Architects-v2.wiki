# Economy

As Afterlife is considered a god-sim game it must follow some restraints within what the player is allowed to do, otherwise it is mearly a construction/sandbox game. Most god-sim games have an easy solution for this and that is to introduce a limitaion on what can be purchased, often with some form of credits or even more commonly money. So Afterlife implemented an economy system to restrain the player so that they can gradually build up their aftelifes and allow certain structures or scenarios to be 'late-game' as it might require high costs or requirements. 
The Economy System is a critical game mechanic that simulates the in-game economy and manages the player's money. It is designed to create a sense of realism and challenge for the player while providing opportunities for strategic decision-making. 

## Goals
- To create a believable in-game economy system.
- To provide the player with a challenge to manage their resources and make strategic decisions.
- To create events and situations that provide the player with unique opportunities and challenges.

## Gameplay Mechanics

The EconomyManager class is responsible for managing the in-game economy. It tracks the player's money, calculates money generation and loss, and dictates the time required for an in-game year to pass. Once an in-game year has passed, it calls the YearUpdate() function to calculate how much money is supposed to be generated and used within that year.

Money is generated in two methods: population gain and generated from the existing population. The money from the existing population is calculated by getting the total population from the PopulationManager class and multiplying it by the money_per_soul variable within the EconomyManager. The money from population gain is calculated by getting the change in population from the last year as tracked by [prev_year_population] and multiplying it by the soul rate of the population.

The soul rate can be calculated by getting the average tile population from the BuildingManager and PopulationManager classes and dividing it by the current year that the player is on. Additionally, the EconomyManager subtracts the total cost of road upkeep from the player's money and adds the generated money from the souls in buildings.

The player can also purchase structures using the PurchaseStructure function. If the player has enough money, the cost is deducted from the player's money, and the function returns true, otherwise it returns false.

## Implementation

The EconomyManager class will be implemented in C++ and will use other classes such as the PopulationManager and BuildingManager to track population and structure data. The class will contain functions for setting and reading various variables related to the economy such as the player's money, total roads, and year.

## Conclusion

The Economy System is a critical component of the game that provides the player with a challenge to manage their resources and make strategic decisions. By simulating real-world economic concepts and generating unique events, the system creates a sense of realism and engagement for the player.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Oscar Wilkinson