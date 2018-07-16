#### Note: It is still a plan

```lua
local validCards(deck, color, num)
    return deck.cards.whereOr("color","=",color,"num","=",num)
end


function onPlayerTurn(player, lastCard)
    local deck = player.decks["hand"]
    local valid = validCards(deck, lastCard.color, lastCard.value)
    local card = player.chooseFrom(valid)

    if card then
        card:move(game.decks["tray"])
    end
end

function gameLoop()
    lastCard = game.decks["pull"].getRandom()
    lastCard:move(game.decks["tray"])

    for i, player in game.infIterPlayers() do
        lastCard = onPlayerTurn(player, lastCard)
    end
end

```