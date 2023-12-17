## About
This wiki serves as documentation for the entire project, detailing what each variable and method does as you can only do so much with code comments until you obstruct the code with green.

## What design patterns were used

### Strategy
The strategy pattern allows for the encapsulation of behaviours under a single abstraction or interface, allowing for easier interchangeability. Such was used for the ICommand, ISquare and ICard interfaces for different behaviours 

```cs
public class CommandBankrupt : ICommand
{
    public CommandBankrupt(Player player) => this.player = player;

    Player player;
    public void Execute()
    {
        player.IsBankrupted = true;
    }

    public string Log()
    {
        return $"{player.Name} is now Bankrupted and has lost the game";
    }
}
```
```cs
public class CommandBuyProperty : ICommand
{
    public CommandBuyProperty(Player player, OwnableLand land)
    {
        this.player = player;
        this.land = land;
    }

    Player player;
    OwnableLand land;
    bool NoMoney;
    public void Execute()
    {
        if (player.Money < land.Cost || land.Owner != null)
            NoMoney = true;
        else
            land.BuyProperty(player);
    }

    public string Log()
    {
        return !NoMoney ? $"{player.Name} bought {land.Name} for {land.Cost}" : $"{player.Name} tried to buy {land.Name}";
    }
}
```
### Factory
The factory pattern allowed for the creation of subclasses of an abstraction or interface based on the parameters set. This was very helpful when creating  Cards and Squares for their different types 

![image](https://github.com/InsomniacSnorlax/Monopoly/assets/94978222/66990dd7-fc3d-43df-8d24-62ac28604d93)


### Command
Although not the traditional way of implementing the Command pattern as normally it would be chosen for undo purposes, I chose to slightly alter it for logging purposes. Using this design pattern I am able to store each ICommand that was ever triggered and stored within the CommandInvoker which also doubles as an input handler and detects which command should be created.

![image](https://github.com/InsomniacSnorlax/Monopoly/assets/94978222/939c206c-a743-43c4-a1ca-e944c7123641)

You may be wondering why there is a set value for the Instance. Below I created a CommandInvoker operator +() in order to help activate the logs as well as print the logs while adding them to the list in one go. The use case is as follows:

```cs
CommandInvoker.Instance += new CommandSelectProperty(player);
```
```cs
public static CommandInvoker operator +(CommandInvoker origin, ICommand command)
{
    reset = true;
    Console.Clear();
    origin.Logs.Enqueue(command);
    command.Execute();
    Console.WriteLine(command.Log());
    Console.WriteLine();
    return origin;
}
```


### Singleton
CommandInvoker, Board and Bank use the singleton approach as it is guaranteed that there will only be one of them existing at a time. It also allows for other scripts to reference important data such as the Board's currentPlayer to detect which player scripts should be affecting.

![image](https://github.com/InsomniacSnorlax/Monopoly/assets/94978222/b1479604-3499-4ac9-9c3c-1134940c81e4)
