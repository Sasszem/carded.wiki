#### Card
The `Card` type stores a reference to an in-game card, and can manipulate it   
Attributes:
 - all attributes set in card description file
 - id: internal reference id
 - deck: the current deck the card is in   

Methods:
 - `move(deck)`: moves the card to the specified deck
 - `movePublic(deck)`: moves the card to the specified deck, overriding visibility

#### Deck
The `Card` type stores a reference to an in-game deck, and can manipulate it   
Attributes:
 - all attributes set in deck description file
 - id: internal reference id
 - cards[]: the cards in the deck

Methods:
 - `contains(card)`: tests if a specified card is in the deck, and returns it

#### Player
The `Player` type stores a reference to an in-game card, and can manipulate it   
Attributes:
 - id: internal reference id
 - decks[]: the decks of the player

Methods: 
 - none yet?

#### Collection
The collection is really just a Lua list, with some more functionality
It can be accessed like a normal list. Note that indexes in Lua start with 1!

Attributes:
 - length

Methods:
 - filter(function) - create a new list of the items which matches the filter function
 - map(function) - create a new list based on a map function