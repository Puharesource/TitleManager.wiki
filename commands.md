# Commands

Example command: `/tm subcmd -paramter1 -paramter2=value argument1 argument2`

| Root CMD | Sub CMD | Arguments | parameters | Description |
|----------|---------|-----------|------------|-------------|
| /tm | reload     | (none)             | (none) | Reloads the configuration file. |
| /tm | bc         | <message>          | silent, fadein, stay, fadeout, world, bungee, radius | Sends a title message to everyone on the server, put `<nl>` or `{nl}` or `%nl%` inside the message, to add a subtitle. |
| /tm | msg        | <player> <message> | silent, fadein, stay, fadeout, bungee                | Sends a title message to the specified player, put `<nl>` or `{nl}` or `%nl%` inside of the message, to add a subtitle. |
| /tm | abc        | <message>          | silent, world, bungee, radius                        | Sends an actionbar title message to everyone on the server. |
| /tm | amsg       | <player> <message> | silent, bungee                                       | Sends an actionbar title message to the specified player. |
| /tm | animations | (none)             | (none)                                               | Lists all currently loaded animations. |

**NOTE**: Putting animation:NAME-OF-ANIMATION, will display the given animation instead.

### Parameters
| Parameter | Example | Description|
|-----------|---------|------------|
| -silent   | `-silent`                       | Makes it so that the command won't return any response text. (Useful for voting commands as the console won't be spammed by messages anymore.) |
| -fadein   | `-fadein=20`                    | Sets the fade in time in ticks of a hovering message. |
| -stay     | `-stay=40`                      | Sets the stay time in ticks of a hovering message.   |
| -fadeout  | `-fadeout=20`                   | Sets the fade out time in ticks of a hovering message. |
| -world    | `-world=world_nether`           | Sends the message to the specified world. |
| -bungee   | `-bungee` or `-bungee=myserver` | Sends the message to the specified server or to all servers behind BungeeCord. |
| -radius   | `-radius=20`                    | Sends a message to all servers within the specified radius. |