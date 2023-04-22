# Economy

As Afterlife is considered a god-sim game it must follow some restraints within what the player is allowed to do, otherwise it is mearly a construction/sandbox game. Most god-sim games have an easy solution for this and that is to introduce a limitaion on what can be purchased, often with some form of credits or even more commonly money. So Afterlife implemented an economy system to restrain the player so that they can gradually build up their aftelifes and allow certain structures or scenarios to be 'late-game' as it might require high costs or requirements.

## Goals
- To create a believable in-game economy system.
- To provide the player with a challenge to manage their resources and make strategic decisions.
- To create events and situations that provide the player with unique opportunities and challenges.

## Gameplay Mechanics

The EconomyManager class is responsible for managing the in-game economy. It tracks the player's money, calculates money generation and loss, and dictates the time required for an in-game year to pass.

Money is generated in two methods: population gain and from the existing population.
Money is lost with one method: structure upkeep, or limited to road upkeep.

The manager must also allow the player to purchase structures using the a purchase structure function.

## Implementation

The EconomyManager class will use other classes such as the PopulationManager and BuildingManager to track population and structure data. The class will contain functions for setting and reading various variables related to the economy such as the player's money, total roads, and year.

## Conclusion

The Economy System is a critical component of the game that provides the player with a challenge to manage their resources and make strategic decisions. By simulating real-world economic concepts and generating unique events, the system creates a sense of realism and engagement for the player.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Oscar Wilkinson