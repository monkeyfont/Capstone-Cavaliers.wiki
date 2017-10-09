## How they are placed into the deck:

They are player cards, and can be drawn from the player deck.

After the players have been dealt their initial cards, the player deck is split into the number of epidemic cards.
Each epidemic card is added into each split pile. Each pile is then shuffled and added back together.

This means, each epidemic card will roughly been drawn in equal intervals.


## What they do

When an epidemic card is drawn, the game should be immediately stopped. The bottom card of the infection deck is drawn, and that city is infected with 3 tiles. This can cause an outbreak on that city.

The infection discard pile is then shuffled and added back on top of the infection deck.

**It is possible to draw 2 epidemic cards in the same draw stage. In this case, the first one is handled, then the second.**


## Backend logic

This is handled in the endOfRound() function. Players first draw their cards, and they are added to their hand. The code then calls processEpidemics(), which checks through each player's hand to see if there is an epidemic(s).
It then carries out the epidemic logic, where it calls infectCity() to infect.
It then returns a dictionary {epidemic:bool epidemicCities:[], infections:[]} where each city in cities is the city hit by the epidemic. 
