This page describes the messages used by the message bus.
The messages are sorted into categories

### DataQuery

#### DataQuery
 - String uri
 - Int id - auto-generated

#### DataQueryResponse
 - Object data
 - Int response - matches query's id

### CardManager

#### init
 - initiates component
 - loads file resources

#### ListCards
 - List<Card> cards
 - automatically sent by the CM on init

#### ListDecks
 - List<Deck> decks
 - automatically sent by the CM on init

#### MoveCard
 - String to
 - Int id

### Lua

#### init
 - initiates LuaComponent
 - loads and runs file resources

#### mainLoop
 - start mainLoop