# Start of Bot Creation

So we would need to install the following stuff that are located in Nuget of Visual Studio(Assuming that's what you are using).

**Discord.Net**,
**Discord.Net.Commands**,
**Discord.Net.Core**,
**Discord.Net.Websocket**

[Mind you I actually don't use commands or websockets in here but its good if you plan to use on future stuff]

So once we have everything imported we would need to start with the Program.cs file.
This will be the main script that will run our bot.

```cs
public static void Main(string[] args)
            => new Program().MainAsync().GetAwaiter().GetResult();
```

**We start with Main() since this will essentially run the Bot functionality.**

```cs
public async Task MainAsync()
{
      _client = new DiscordSocketClient();
      var token = "TOKEN";
      await _client.LoginAsync(TokenType.Bot, token);
      await _client.StartAsync();
      await Task.Delay(-1);
}
```

**MainAsync() is where we will store all the bot functionality.**
The Token is meant to login to the bot account so you will need to get that from the developer portal.

You will see that we have some missing variables and thats because in **MainAsync()** we have a variable called _client.
Add the variable above all the code in program.

```cs
private DiscordSocketClient _client;
```

So for a more understanding before we get the bot fully running, if you run the program nothing on the console will show up because we aren't creating any logs.
To create some debugging logs we can call when the bot is booting up.

```cs
private Task Log(LogMessage msg)
        {
            Console.WriteLine(msg.ToString());
            return Task.CompletedTask;
        }
```
We now have the logging but you have to plug this into the **MainAsync()** so it references it.

```cs
_client.Log += Log;
```

Now that everything is ready for bot just run it and it should load.

##  Storing Commands
We need to store the commands in another void in the main program that also links up to **MainAsync()**
We will call this private void "_client_MessagedReceived"

```cs
private async Task _client_MessageReceived(SocketMessage arg)
{
      // Code
}
```
We need to also get the commands class so we will create another Variable above
```cs
private Commands _cmd;

public async Task MainAsync()
{
      _cmd = new Commands();
      _client.MessageReceived += _client_MessageReceived;
}
```



##  Full Code
```cs
private DiscordSocketClient _client;
private Commands _cmd;

public static void Main(string[] args)
            => new Program().MainAsync().GetAwaiter().GetResult();

public async Task MainAsync()
{
      _client = new DiscordSocketClient();
      _cmd = new Commands();
      _client.Log += Log;
      _client.MessageReceived += _client_MessageReceived;
      var token = "TOKEN";
      await _client.LoginAsync(TokenType.Bot, token);
      await _client.StartAsync();
      await Task.Delay(-1);
}
```