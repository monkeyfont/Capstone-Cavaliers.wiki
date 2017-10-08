## Medic

1. Remove all cubes of a single color when you treat a city.
2. Administer known cures for free upon moving.

in code: implemented in generic 
1. treatDisease() and 
2. __medicCureAfterMove(self, playerObj, cityObj). This is placed inside every function that would move a player. 

## Researcher

-You may give a player cards from your hand for 1 action per card. 
-Both of your pawns must be in the same city, but it doesn't matter which city you are in.
_(shareKnowledge take/give but card name does not have to be the city name)_

in code: implemented in shareKnowledgeTake() and shareKnowledgeGive() functions.

## Scientist

-You only need 4 cards of the same color to discover a cure.

in code: implemented in discoverCure() function

## Dispatcher

1. Move your fellow players' pawns on your turn as if they were your own.
2. Move any pawn to another city containing a pawn for 1 action.

in code new functions: 1 .dispatcherMove(), 2. dispatcherTeleport()

## Operations Expert

1. You may build a Research Station in your current city for one action.
2. Once per turn at a research station you may spend an action and discard any city card to move to any city.

in code new functions: 1. uses generic buildResearchStation() 2. operationsTeleport()