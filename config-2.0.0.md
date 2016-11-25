# Config
The configuration file allows you to edit different aspects of the plugin.

### Default config
````yaml
config-version: 1

debug: false
using-config: true
using-bungeecord: false
legacy-client-support: false
check-for-updates: true

player-list:
  enabled: true
  header:
  - ''
  - 'My Server'
  - ''
  footer: '${right-to-left} &b%{online}&7/&b%{max} &7Online Players ${left-to-right}'

welcome-title:
  enabled: true
  title: 'Welcome to My Server'
  subtitle: 'Hope you enjoy your stay'
  fade-in: 20
  stay: 40
  fade-out: 20
  first-join:
    title: 'Welcome to My Server'
    subtitle: 'This is your first time!'

welcome-actionbar:
  enabled: true
  title: 'Welcome to My Server'
  first-join: 'Welcome to My Server, this is your first time!'

placeholders:
  number-format:
    enabled: true
    format: '#,###.##'
  date-format: 'EEE, dd MMM yyyy HH:mm:ss z'

messages:
  command-version:
    description: 'Gives you the current running version of TitleManager'
    version: '&aThe server is running %version'
  command-reload:
    description: 'Reloads TitleManager'
    reloaded: '&aTitleManager reloaded'
  command-animations:
    description: 'Displays all loaded animations'
    format: '&aLoaded animations (&f%count&a): %animations'
    separator: '&f, &a'
  command-scripts:
    description: 'Displays all loaded scripts'
    format: '&aLoaded scripts (&f%count&a): %scripts'
    separator: '&f, &a'
  command-broadcast:
    description: 'Broadcasts a title to the server'
    usage: '<title>|<title\nsubtitle>'
    title-sent: '&aYou have broadcasted the title "&r%title&a".'
    subtitle-sent: '&aYou have broadcasted the subtitle "&r%subtitle&a".'
    both-sent: '&aYou have broadcasted the titles "&r%title&a" "&r%subtitle&a".'
  command-abroadcast:
    description: 'Broadcasts an actionbar title to the server'
    usage: '<title>'
    sent: '&aYou have broadcasted the actionbar title "&r%title&a".'
  command-message:
    description: 'Sends a title to the specified player'
    usage: '<player> <title>|<title\nsubtitle>'
    title-sent: '&aYou have sent %player the title "&r%title&a".'
    subtitle-sent: '&aYou have sent %player the subtitle "&r%subtitle&a".'
    both-sent: '&aYou have sent %player the titles "&r%title&a" "&r%subtitle&a".'
    invalid-player: '&c%player is not a valid player.'
  command-amessage:
    description: 'Sends an actionbar title to the specified player'
    usage: '<player> <title>'
    sent: '&aYou have sent %player the actionbar title "&r%title&a".'
    invalid-player: '&c%player is not a valid player.'
````

| Field Parent              | Field Child  | Description                                                                                                                                                    |
| --------------------------| -------------| ---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| config-version            |              | This should never be changed.                                                                                                                                  |
| debug                     |              | Prints out verbose messages in the console. This should only be used when doing troubleshooting.                                                               |
| using-config              |              | This field toggles the use of the inbuilt features on and off.                                                                                                 |
| using-bungeecord          |              | This field allows you to turn the bungeecord related variables on or off.                                                                                      |
| legacy-client-support     |              | Tries to imitate the actionbar title functionality for 1.7 clients, by faking a name change the item that the player is currently holding.                     |
| check-for-updates         |              | Turns update checking on or off.                                                                                                                               |
| player-list               |              | The tabmenu is the player list that is shown whenever you hold the `TAB` key in-game. This section will allow you to add a header / footer, to the player list.|
| player-list               | enabled      | Turns this feature on or off                                                                                                                                   |
| player-list               | header       | Sets the header of the player list for all players. (Value can be a `List` or a `String`)                                                                      |
| player-list               | footer       | Sets the footer of the player list for all players. (Value can be a `List` or a `String`)                                                                      |
| welcome-title             |              | Sends a title and a subtitle to the player in the middle of the player's screen when they join the server.                                                     |
| welcome-title             | enabled      | Turns this feature on or off.                                                                                                                                  |
| welcome-title             | title        | Sets the title shown when the player joins the server.                                                                                                         |
| welcome-title             | subtitle     | Sets the subtitle shown when the player joins the server.                                                                                                      |
| welcome-title             | fade-in      | Sets how long it takes for message to fade onto the player's screen, calculated in ticks (20 times a second).                                                  |
| welcome-title             | stay         | Sets how long it takes for the message to fade off of the player's screen, calculated in ticks (20 times a second).                                            |
| welcome-title             | fade-out     | Sets the amount of time for which the message stays on the player's screen, calculated in ticks (20 times a second)                                            |
| welcome-title             | first-join   | This title will only be shown to new players.                                                                                                                  |
| welcome-title.first-join  | title        | Sets the title shown when the player joins the server for the first time.                                                                                      |
| welcome-title.first-join  | subtitle     | Sets the subtitle shown when the player joins the server for the first time.                                                                                   |
| welcome-actionbar         |              | Sends a title above the player's actionbar when they join the server.                                                                                          |
| welcome-actionbar         | enabled      | Turns this feature on or off.                                                                                                                                  |
| welcome-actionbar         | title        | The title shown to the player.                                                                                                                                 |
| welcome-actionbar         | first-join   | This title will only be shown the first time the player joins the server.                                                                                      |
| placeholders              | number-format| This section contains everything to do with formatting of numbers in the titles.                                                                               |
| placeholders.number-format| enabled      | This turns this section on or off.                                                                                                                             |
| placeholders.number-format| format       | The format of which the numbers are displayed.                                                                                                                 |
| placeholders              | date-format  | The format of the date shown. Follows the formatting founds [here](http://www.java2s.com/Tutorial/Java/0040__Data-Type/SimpleDateFormat.htm).                  |
| messages                  | *            | All of the messages displayed in-game.                                                                                                                         |

**NOTE #1**: Adding `${name-of-animation}` will display the given animation instead.  
**NOTE #2**: Adding `%{name-of-placeholder}` will display the given placeholder instead.  
**NOTE #3**: Adding `${name-of-script:My fancy text}` will display an animation generated by the script `name-of-script` with the input `My fancy text`.

**Issues with Unicode / UTF-8 characters?**: Have a look at https://github.com/Puharesource/TitleManager/wiki/Unicode---UTF-8-characters-for-TitleManager