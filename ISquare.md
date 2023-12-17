## Description
The backbone of the Squares that the players can land on, triggering the effects dependant on the square.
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
# Squares
Below are the squares currently implemented into the Monopoly project. With the ISquare interface, many custom properties can be added in the future.

## Cards
Cards take in Type for Community or Chance and activates the CommandPickCard 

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

## Property

## Railroad

## Utility
