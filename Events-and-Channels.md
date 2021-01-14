# Websockets

Sockets are configured to listen on authenticated user connections, on API port 6001. See `api/resources/js/app.js` for connection example.

# Broadcasted events and channel lists

This sections lists channel names and the events they broadcast. Names in the parentheses define available event properties.

## games.{id}

Contains events related to the single game:

- GameFinished(game) - game is updated game instance
- GameUpdated(game) - game is updated game instance
- SquadMembersChanged(squad) - squad is fresh Squad model instance with new members list
- GameVotingStarted(game, timer) - timer is ammount of time for which voting is active

## user.{id}
- WalletCharged(wallet, ammount) - wallet is a fresh model which contains new balance, ammount is self-explanatory