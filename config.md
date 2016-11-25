# Config

### Default config
The default config allows you to show static text, to the player. With the use of the Title messages, Actionbar Title messages and the tabmenu header and footer.
Underneath, you can see a copy of the default config.
````yaml
usingConfig: true
config-version: 3
using-bungeecord: false
legacy-client-support: false
tabmenu:
  enabled: true
  header: '&7Puharesource''s\n&7Test Server'
  footer: animation:footer
welcome_message:
  enabled: true
  title: '&7Welcome back &a{PLAYER}&7!'
  subtitle: '&7To my server'
  fadeIn: -1
  stay: -1
  fadeOut: -1
  first-join:
    title: '&7Welcome to Puharesource''s Test Server'
    subtitle: '&a{PLAYER}'
actionbar-welcome:
  enabled: true
  message: '&a&lWelcome!'
  first-join:
    message: '&2&lWelcome It''s your first time!'
number-format:
  enabled: true
  format: '#,###.##'
date-format:
  format: EEE, dd MMM yyyy HH:mm:ss z
disabled-variables:
- 'my-disabled-variable'
- 'also-called-placeholders'
````

| Field Parent | Field Child | Description |
|--------------|-------------|-------------|
| usingConfig | (None) | This field toggles the use of the inbuilt features on and off. If you are not going to use this plugin with the use of other plugins and/or don't want to see any of the messages that TitleManagers shows to the player, then set this field to `false` otherwise keep it at true. |
| using-bungeecord | (None) | This field allows you to turn the bungeecord related variables on and off. |
| config-version | (None) | This field is never to be edited and will result in a wipe of your config, if edited or removed. |
| legacy-client-support | (None) | Tries to imitate the actionbar title functionality for 1.7 clients, by faking the change the name of the item that the player is currently holding. |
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
| disabled-variables | (None) | Allows you to turn off variables, so that they may be displayed in the titles as raw text instead. E.g. {BALANCE} could be disabled, therefor showing {BALANCE} in the title instead of the actual balance of the player. |
**NOTE**: Adding animation:NAME-OF-ANIMATION will display the given animation instead.
**Issues with Unicode / UTF-8 characters?**: Have a look at https://github.com/Puharesource/TitleManager/wiki/Unicode---UTF-8-characters-for-TitleManager