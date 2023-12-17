### Description
The centrepiece of this project, this class holds data for all the squares, players and cards.

| Properties| Type | --- |
| --- | --- | --- |
| Instance | Board | Holds the static instance of the board which can be referenced anywhere |
| Squares | List | List of ISquare data |
| Players | List | List of Players in the game |
| CurrentPlayer | Player | The player currently doing their turn |
| ChanceCards | Queue | A list of ICard with the type of chance |
| CommunityCards | Queue | A list of ICard with the type of community |
| FinishedGame | bool | Signified when the game ends hence breaking out of the while loop |
| Turn | int | Current turn of the game |
| EndTour | int | At which tour should the game end |
| Tours | int | Current tour of the game |

| Methods | |
| --- | --- |
| Init | This is used to initialise the players and the EndTour for the board |
| Play| The main method that starts and keeps the game in play until FinishedGame is true |
| SendPlayerTo | This method automatically triggers if Money falls below zero and will first attempt to sell all houses. Then It will attempt to mortgage properties until there is nothing left. If the combined funds from both and the Player's money are still below zero, it will declare the Player bankrupt hence losing the game |


# Bank
### Description
Only used to keep track of how many houses and hotels are allowed.

| Properties| Type | --- |
| --- | --- | --- |
| Instance | Bank | Holds the static instance of the Bank which can be referenced anywhere |
| Houses| int| Number of Houses allowed in the game |
| Hotels | int| Number of Hotels allowed in the game |