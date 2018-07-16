#### NOTE: This is not implemented yet

This engine uses a message-bus architecture, with many connected systems   
(see Michael Kissner's great [article](https://www.gamasutra.com/blogs/MichaelKissner/20151027/257369/Writing_a_Game_Engine_from_Scratch__Part_1_Messaging.php) on Gamasutra)

The following systems are connected to the message bus:
 - Lua
 - Network
 - Console
 - CardsManager
 - PlayersManager
 - ...

## Systems:

#### The `Lua` system
This system is responsible for the main game logic, trough `Lua scripting`
See Lua API

#### Network
This system connects the server to the remote clients

#### Console
This system is a dev console which prints messages from the message bus, and send messages inputed

#### CardsManager
This system manages card and deck data, moves cards and so on

#### PlayersManager
This system manages player data