### Description
The backbone of the Cards that the players pick, triggering the effects dependent on the drawed Card.
```cs
public interface ICard
{
    public string Text { get; }
    public SquareType cardType { get; }
    public void PlayEffect();
}
```
## CardFactory
Using the factory pattern, the CardFactory can choose which ICard to return based on the parameters set. In this case, the parameters come from the Cards.csv file column for type.

```cs
public static class CardFactory
{
    public static ICard CreateCards(this string[] parameter)
    {
        string effect = parameter[4];
        ICard card = null;
        if (effect.ToLower().Contains("move")) card = new CardEffecfMove(parameter);
        else if (effect == "JailFree") card = new CardEffectJailFree(parameter);
        else if (effect == "GoToJail") card = new CardEffectJail(parameter);
        else if (effect == "Money") card = new CardEffectMoney(parameter);
        else if (effect == "Player") card = new CardEffectPlayerMoney(parameter);
        else if (effect == "Repair") card = new CardEffectRepair(parameter);

        return card;
    }
}
```
# Cards
Below are the currently implemented Cards into the Monopoly project. With the ICard interface, many custom properties can be added in the future.

## BaseCardEffect
Cards take in Type for Community or Chance and activate the CommandPickCard 

| Properties| Type | --- |
| --- | --- | --- |
| Text| string | The text found on the card |
| parameters | string[] | The split string row of the card in the Card.csv file |
| cardType | SquareType | Reuse to use Community and Chance instead of making a new enum |


| Methods | |
| --- | --- |
| PlayEffect | A virtual method that allows for inheriting classes to override and play the effects on the card type |

### CardEffectMove
Controls the behaviour of what happens when the player lands on a Square. The enums will directly influence what exactly happens, whether the player gets Go rewards or has to pay rent.
```cs
MoveEffects moveEffect;
public enum MoveEffects
{
    Rent,
    Dice,
    Go
}
```

### CardEffectJail
Sends the player to jail
```cs
public override void PlayEffect()
{
    CommandInvoker.Instance += new CommandGoToJail(Board.Instance.CurrentPlayer);
}
```

### CardEffectJailFree
Gives the player a Get out of jail free card
```cs
public override void PlayEffect()
{
    Board.Instance.CurrentPlayer.JailFreeCards++;
}
```

### CardEffectMoney
The Player is given the allotted money, whether the value is negative or positive.
```cs
int value;

public override void PlayEffect()
{
    Board.Instance.CurrentPlayer.Money += value;
}
```

### CardEffectPlayerMoney
Gives or takes money which affects all the players including the Player that picked the card
```cs
int value;

public override void PlayEffect()
{
    Player currentPlayer = Board.Instance.CurrentPlayer;

    currentPlayer.Money += value;

    Board.Instance.Players.ForEach(e => {
        if (e != currentPlayer) e.Money += -value;
    });
}
```
### CardEffectRepair
Player has to pay the repair fee for each property they own. Houses and hotels have their own prices;
```cs
int houseCosts;
int hotelCosts;

public override void PlayEffect()
{
    Player currentPlayer = Board.Instance.CurrentPlayer;
    int totalHouses = 0;
    int totalHotels = currentPlayer.OwnedProperties.FindAll(e => e.TryGetValue<Property>(out Property property) && property.Houses == 5).Count;

    currentPlayer.OwnedProperties.ForEach(e =>
    {
        if (e.TryGetValue<Property>(out Property property) && property.Houses < 5) totalHouses += property.Houses;
    });

    int totalCost = hotelCosts * totalHotels + houseCosts * totalHouses;

    currentPlayer.Money -= totalCost;
}
```
