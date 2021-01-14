# Preamble

Please see /games endpoint api docs first before reading this explanation

# Creating a game
Endpoint body paramaters which impact game creation and need to be explained:
- public - if the game is marked private, only owner will see it on map, and its data can be gathered only by invite code endpoint.
- start_date - if it is set in the future, the game will start at the specified time.
- bet - if set to zero, anyone can access the game, otherwise they will be denied
- duration - by default games are ended after an hour after the start_date. You can customize this time (in seconds) here
- rated - if this is set to true, users and teams will have their elo calculated after the game

# Game course explained
Games are ended after an hour of their start_date. Sending start_voting event will initiate a timer (an event will be sent about this action), after which game will be ended earlier. Game owner can also end the game early with end_game command. So the final game flow is:

- User creates a game. After an hour, it will be deleted by regular cron job if start_game was not set or it was not completed.
- Users can then join game squads. They can be denied if they have insufficient funds, or the game has team type, and squad was already locked for a team (user from another team joined this squad).
- After the game start_date, it has officialy begun. Owner can end it early with end_game, it can be finished after voting timer (after start_voting) command, or it can finish naturally after an hour from start_date. Before game completion, users can report game votes.
- When the game ends, ranking points are assigned, player balances are updated according to the bets (bets of losing players are divided equally among the winners), and the game is marked complete. Database is also updated with match history for each of participants.

Each time when user joins a squad, game is finished or another update occurs, event will be emitted and published through websockets. See events page to what is emitted.