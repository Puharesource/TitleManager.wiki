# Config

### Default config
The default config allows you to show static text, to the player. With the use of the Title messages, Actionbar Title messages and the tabmenu header and footer.
Underneath, you can see a copy of the default config.
````
usingConfig: true
config-version: 2

tabmenu:
  enabled: true
  header: '&3MyServer'
  footer: 'animation:test1'
welcome_message:
  enabled: true
  title: '&5Welcome back {PLAYER}!'
  subtitle: '&dTo sweggy mc sweg!'
  fadeIn: -1
  stay: -1
  fadeOut: -1
  first-join:
    title: '&5Welcome to MyServer {PLAYER}'
    subtitle: '&dHope you will enjoy your stay here!'
number-format:
  enabled: true
  format: '#,###.##'
````

| Field Parent | Field Child | Description |
|--------------|-------------|-------------|
| usingConfig | (None) | This field toggles the use of the inbuilt features on and off. If you are not going to use this plugin with the use of other plugins and/or don't want to see any of the messages that TitleManagers shows to the player, then set this field to `false` otherwise keep it at true. |
| config-version | (None) | This field is never to be edited and will result in a wipe of your config, if edited or removed. |
| tabmenu | (None) | The tabmenu is the player list that is shown whenever you hold the `TAB` key in-game. This section will allow you to add a header / footer, to the player's tabmenu. |
| tabmenu | enabled | Turns this feature on or off |
| tabmenu | header/footer | Allows you to change the message shown to the player in the tabmenu. To add multiple lines put \n in your message to split it. |
| welcome_message | (None) | Welcome message allows you to show a message once a player joins the server, in the middle of the player's screen. |
| welcome_message | enabled | Turns this feature on or off. |
| welcome_message | title/subtitle | Allows you to change the message shown to the player on join. |
| welcome_message | fadeIn | Sets how long it takes for message to fade onto the player's screen, calculated in ticks (20 times a second). |
| welcome_message | stay | Sets how long it takes for the message to fade off of the player's screen, calculated in ticks (20 times a second). |
| welcome_message | fadeOut | Sets the amount of time for which the message stays on the player's screen, calculated in ticks (20 times a second) |
| welcome_message | first-join | This title will only be shown to new players. |
| first-join | title/subtitle | Allows you to change the message shown to the player on their first join. |
| number-format | (None) | This section contains everything to do with formatting of numbers in the titles. |
| number-format | enabled | This turns this section on or off. |
| number-format | format | The format of which the numbers are displayed. |
**NOTE**: Adding animation:NAME-OF-ANIMATION will display the given animation instead.