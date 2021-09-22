So we would need to install the following stuff that are located in Nuget of Visual Studio(Assuming that's what you are using).

**Discord.Net**,
**Discord.Net.Commands**,
**Discord.Net.Core**,
**Discord.Net.Websocket**

[Mind you I actually don't use commands or websockets in here but its good if you plan to use on future stuff]

So once we have everything imported we would need to start with the Program.cs file.
This will be the main script that will run our bot.

`
public static void Main(string[] args)
            => new Program().MainAsync().GetAwaiter().GetResult();
`

We start with Main() since this will essentially run the Bot functionality.