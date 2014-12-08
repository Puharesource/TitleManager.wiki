# Tabmenu titles
`TabTitleObject.java` controls everything to do with the header and footer on the Tabmenu (aka the playerlist).
##### Simple example header/footer functions
This will change the header and footer of a given player's tabmenu.
````java
void sendHeaderAndFooter(Player player, String header, String footer) {
  new TabTitleObject(header, footer).send(player);
}
````
This will change just the header of a given player's tabmenu.
````java
void sendHeader(Player player, String header) {
  new TabTitleObject(header, TabTitleObject.Position.HEADER).send(player);
}
````
##### Simple example event
````java
@EventHandler
public void onTabTitleChange(TabTitleChangeEvent event) {
  if (true)
    event.setCancelled(true);
  else event.setCancelled(false);
}
````