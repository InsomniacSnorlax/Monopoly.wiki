# Player

### Description
Player is a base class that contains the necessary to play Monopoly with the ability to sell houses and mortgage automatically when the Player's money is below zero 

| Properties| Type | --- |
| --- | --- | --- |
| Name | string| Name of Player |
| OwnedProperties | List<OwnableLand> | List of ownable properties under the player |
| DiceRollHistory | Queue<CommandRollDice> | Kept logs of the player's dice rolls |
| DiceRoll | int | Dice roll buffer before adding to the Player's CurrentSquare location |
| CurrentSquare | int | The current title ID position the Player is currently on |
| Rotations | int | The number of times the Player has gone around the board (Touched Go) |
| RolledDouble | int | Keeps track if the player is too lucky with double dice rolls |
| IsInJail | bool | Tracks if the Player is in Jail |
| IsBankrupted | bool | This is the loss condition if the Player ever chooses or runs out of money |
| JailFreeCards | int | Bribery |
| Money | int | Connected to m_Money, this will automatically trigger SellAssets() if ever below zero |
| CurrentlySelling | bool | To ensure SellAssets() is not triggered multiple times while in the process of selling |

| Methods | |
| --- | --- |
| SellAssets | This method automatically triggers if Money falls below zero and will first attempt to sell all houses. Then It will attempt to mortgage properties until there is nothing left. If with the combined funds from both and the Player's money is still below zero, it will declare the Player bankrupt hence losing the game |
