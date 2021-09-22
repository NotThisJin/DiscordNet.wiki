# Bot Commands!

This is where we will start making commands for the bot!
We will have a variety of commands that would work for normal users or only users with a certain role!

##  Ping Pong Command
Ping Pong, very simple but that's a perfect place to start.

We will store all of our commands in a new class so we don't clutter the Main Program.
If you don't know how to create class you can right click the anywhere in the solution explorer there should be a button called "Add" go to it and add the bottom of Add there should be a button called "Class", click it and named it Commands.cs

Lets create our first command by making a new public void, called PingPong().

```cs
public void PingPong()
{

}
```

In this case I won't be using the [Commands("PingPong")] because I personally haven't learned it.
So to construct the command we will be finding out what the user is saying and if their msg starts with the command.

```cs
public void PingPong(SocketMessage arg)
{
     if(arg.Content.StartsWith("!Ping"))
     {
     
     }
}
```

What we just added was **SocketMessage arg** and the command prompt.
We need to add code for the bot to Pong us back so we will add some new code.

```cs
public void PingPong(SocketMessage arg)
{
     if(arg.Content.StartsWith("!Ping"))
     {
         await arg.Channel.SendMessageAsync($"{arg.Author.Mention} Pong!")
     }
}
```

Very simple, all we did was tell the bot to send us a message back with pong while mentioning the person who send the command