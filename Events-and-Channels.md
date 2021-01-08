# Websockets

Sockets are configured to listen on authenticated user connections, on API port 6001. See `api/resources/js/app.js` for connection example.

# Broadcasted events and channel lists

This sections lists channel names and the events they broadcast. Names in the parentheses define available event properties.

## games.{id}

Contains events related to the single game:

- GameFinished(game)
- GameUpdated(game)
- UserJoinedSquad(squad, user)
- UserChangedSquad(squads)
- UserLeftSquad(squad, user)

