### Description
The backbone of the Squares that the players can land on, triggering the effects dependent on the square.
```cs
public interface ISquare
{
    string Name { get; }
    SquareType Type { get; }
    int Position { get; }
    void Landed();
}
```

### Enum
```cs
public enum SquareType
{
    Jail,
    Chance,
    Community,
    Property,
    Go,
    Rail,
    Tax,
    GoToJail,
    Parking,
    Utilities
}
```

## SquareFactory
Using the factory pattern, the SquareFactory can choose which ISquare to return based on the parameters set. In this case, the parameters come from the Properties.csv file column for type.

```cs
switch (parameter[1])
{
    case "Property":
        square = new Property(parameter);
        break;
     ....
}
```
# Squares
Below are the squares currently implemented into the Monopoly project. With the ISquare interface, many custom properties can be added in the future.

## Cards
Cards take in Type for Community or Chance and activate the CommandPickCard 

```cs
public SquareType Type { get; }
public void Landed()
{
    CommandInvoker.Instance += new CommandPickCard(Type);
}
```
## EmptySquare
An Empty square that does nothing on Landed() but will set the name based on Type

```cs
public string Name => Type == SquareType.Go ? "Go" : "Free Parking";
```
## Jail
This square shares between 2 types which are GoToJail and Jail. The Landed() will only activate if the Square's type is of SquareType.GoToJail

```cs
public void Landed()
{
    if (Type != SquareType.GoToJail) return;
    CommandInvoker.Instance += new CommandGoToJail(Board.Instance.CurrentPlayer);
}
```
## Tax
The Tax Square will remove the allotted amount dictated in the Square from the player

```cs
public int Cost { get; }
public void Landed()
{
    CommandInvoker.Instance += new CommandTax(Board.Instance.CurrentPlayer, Cost);
}
```
## OwnableLand
### About
This is the base class with the ISquare implement used for ISquare that can be purchased by the player.

| Properties| Type | --- |
| --- | --- | --- |
| Cost | int| Cost of purchase of the property |
| Color| string | Used to group properties for bonuses |
| Rent| int | The base rent a player will need to pay the Owner when landing on this Square |
| Mortgage| int | The amount the player received when mortgaging a property as well as 10% increase of this when unmortgaging |
| IsMortgaged| bool | If true, the property can not generate rent when other players land on it |
| Owner| Player | The current player that owns the property |

| Methods | |
| --- | --- |
| BuyProperty| Assigns the new owner as well as removing Cost from the Player's money |
| SellProperty | Deassigned the owner and gives half the Cost to the Player's money |
| Mortgaged | Flags IsMortgage and gives the Mortgage cost to the Player's money |
| UnMortgage | Sets IsMortgage to false and takes 110% of the Mortgage from the Player's money |
| PayRent | Takes money from target player and gives it to the owner |
| GetRent | A virtual method to calculate the rent |
| Landed | Checks if the property is owned, if the player isn't the owner and if the property IsMortgaged = false to charge rent |
```cs
public void Landed()
{
    Player currentPlayer = Board.Instance.CurrentPlayer;

    if (Owner != null && currentPlayer != Owner && !IsMortgaged)
    {
        CommandInvoker.Instance += new CommandRent(this, currentPlayer);
    }
}
```

### Property
Rent is based on how many houses the property has
```cs
public int Houses { get; set; }
public int Rent1 { get; }
public int Rent2 { get; }
public int Rent3 { get; }
public int Rent4 { get; }
public int Rent5 { get; }
```
| Methods | |
| --- | --- |
| SellHouse | It checks if the property has 5 houses which counts as a Hotel. Removes either hotels or houses and returns them to the Bank |
| BuyHouse | It checks if the property has 4 houses which it can buy a Hotel. Adds either hotel or houses and takes them back to the Bank |
### Railroad
Calculate the rent based on how many properties of the type Rail the Owner has.

```cs
int Rent2;
int Rent3;
int Rent4;

public override int GetRent()
{
    int Ammount = Owner.OwnedProperties.FindAll(e => e.Type == Type).Count;
    int Rent = this.Rent;

    if (Rent == 2) Rent = Rent2;
    if (Rent == 3) Rent = Rent3;
    if (Rent == 4) Rent = Rent4;

    return Rent;
}
```
### Utility
Calculate the rent based on how many properties of the type Utility the Owner has.
```cs
int Rent1;
int Rent2;

public override int GetRent() => Owner.OwnedProperties.FindAll(e => e.Type == Type).Count == 2 ? Rent2 : Rent1;
```