`Card`s are `Card objects`, which contain attributes pulled from a *card description file*. 
`Card`s are stored in `Deck`s, which are described in a *deck description file*. `Deck`s can contain any number of `Card`s, and they also store their order. `Deck`s hold references to `Card`s, and every `Card` has a reference to the `Deck` it's currently in. 

All `Card`s are also stored in the `CardManager`, a `Component` which handles `Card` storage and moving between `Deck`s. The `CardManager` is responsible for creating the `Card` objects from the *card descriptor file*, but the actual process is done by the `CardsFactory`.

There can be two major type of `Deck`s - (game)global and (player)local. The `CardManager` has a reference to every `Deck` in a `HashMap`, as `Deck`s are identified by their name. Player local `Deck`s are named like `playername.deckname`, and are stored alongside the global `Deck`s.