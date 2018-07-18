
## Storage
### `Card`s and `Deck`s

`Card`s are `Card objects`, which contain attributes pulled from a *card description file*. 
`Card`s are stored in `Deck`s, which are described in a *deck description file*. `Deck`s can contain any number of `Card`s, and they also store their order. `Deck`s hold references to `Card`s, and every `Card` has a reference to the `Deck` it's currently in. 

### `CardManager`
All `Card`s are also stored in the `CardManager`, a `Component` which handles `Card` storage and moving between `Deck`s. The `CardManager` is responsible for creating the `Card` objects from the *card descriptor file*, but the actual process is done by the `CardsFactory`.

### Global and local `Decks`
There can be two major type of `Deck`s - (game)global and (player)local. The `CardManager` has a reference to every `Deck` in a `HashMap`, as `Deck`s are identified by their name. Player local `Deck`s are named like `playername.deckname`, and are stored alongside the global `Deck`s.

## Movement
It is needed to move the `Card`s from one `Deck` into another.
### Notify
It is required to inform the players of the game about a card movement, but we do not want to send every bit of information about it.
### Deck visibility
All decks have their owners. Owners can be in teams. There are  types of visibility level for every de