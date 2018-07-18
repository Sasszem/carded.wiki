#### Note: It is still a plan - but it is a good plan to help me find out what will I need

```lua
local validCards(deck, color, num)
    return filter(deck.cards, function (card) 
        if card.color == color or card.value == num then
            return true
        end
        return false
    end
    )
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