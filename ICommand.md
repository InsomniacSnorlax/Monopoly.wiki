### Description
The backbone of the Commands that logs and executes the actions the player is performing;
```cs
public interface ICommand
{
    public void Execute();

    public string Log();
}
```

## CommandInvoker
Stores the logs and executes specific logs based on key presses

```cs
if (line == "v") CommandInvoker.Instance += new CommandSelectProperty(player);
```

# Commands
Below are the commands currently implemented into the Monopoly project. With the ICommand interface, many custom properties can be added in the future.

## CommandSelectProperty
Command to scan the properties the player owns and allow them to further go into a menu. That menu includes ways to Buy/Sell houses and Mortgage/Unmortgage their properties. As well as selling their Property.

```cs
if (property.TryGetValue(out Property prop))
{
    Console.WriteLine($"B for buy Houses/Hotel");
    Console.WriteLine($"S for sell Houses/Hotel");
}

if (!property.IsMortgaged) Console.WriteLine($"M to mortgage the property");
else Console.WriteLine($"M to unmortgage the property");

Console.WriteLine($"X to sell the property");
Console.WriteLine("Waiting for input....");
```

## CommandBankrupt
Logs and sets the playeras bankrupt

```cs
public void Execute()
{
    player.IsBankrupted = true;
}
```
## CommandBuyHouse
Command to buy a house for a property. It checks the lowest houses from all the owned properties of the same color and determines if it can buy a house or not based on if its jumping ahead instead of buying houses for the other properties first

```cs
var lowest = colorProperties.Min(e => {
    e.TryGetValue(out Property property);
    return property.Houses;
});

if (property.Houses + 1 - lowest < 2)
{
    property.BuyHouse();

    return;
}
```
## CommandBuyProperty
Command to set the Player as the owner of the property if the Player has the money

```cs
public void Execute()
{
    if (player.Money < land.Cost || land.Owner != null)
        NoMoney = true;
    else
        land.BuyProperty(player);
}
```
## CommandGoToJail
Command to set the unlucky Player to jail

```cs
public void Execute()
{
    PreviousSquare = player.CurrentSqure;
    player.RolledDouble = 0;
    player.CurrentSqure = Board.Instance.Squares.FindIndex(e => e.Type == SquareType.Jail);
    player.IsInJail = true;
}
```
## CommandPayFine
Command for Player to bribe I mean pay his way out of jail

```cs
public void Execute()
{
    player.Money -= Jail.PrisonFine;
    player.IsInJail = false;
}
```
## CommandPickCard
Command for the Player to pick a card from either the Community or Chance decks and put the card back at the bottom once finished

```cs
SquareType cardType;
ICard card;
public void Execute()
{
    Queue<ICard> queue = cardType == SquareType.Community ? Board.Instance.CommunityCards : Board.Instance.ChanceCards;

    card = queue.Dequeue();

    card.PlayEffect();

    queue.Enqueue(card);
}
```

## CommandRent
Command for the Owner to demand rent from the unlucky Player that landed on their property

```cs
int rent;
public void Execute()
{
    rent = property.GetRent();

    property.PayRent(player, rent);
}
```

## CommandRollDice
Command for the Player to roll the dice and move. If the dice are double thrice in a roll, they are deemed too lucky and thrown in the slammer. The results of the rolls are saved.

```cs
public int Result1;
public int Result2;
```
## CommandSellHouse
Command for the Player to sell a house on their property. It will first check which is the highest house counts of all the properties the player owns to ensure it follows the rules.
```cs
public void Execute()
{
    var colorProperties = player.OwnedProperties.FindAll(e => e.Color == property.Color);

    var highest = colorProperties.Max(e => {
        e.TryGetValue(out Property property);
        return property.Houses;
    });

    if (property.Houses == highest)
    {
        property.SellHouse();
        return;
    }

    NoSell = true;
}
```
## CommandSellProperty
Command for Player to sell their property at half the cost they bought it. Hard times for the Player indeed.
```cs
public void Execute()
{
    property.SellProperty();
}
```

## CommandTax
Command for Taxing the Player for simply landing on the Tax squares
```cs
public void Execute()
{
    player.Money -= cost;
}
```

## CommandUnMortgage
Command for unmortgaging a property so it can start charging rent from other unlucky Players that land on it
```cs
public void Execute()
{
    mortgageAmount = land.UnMortgage();
    player.Money -= mortgageAmount;
}
```