# Actionbar Object
`ActionbarTitleObject.java` controls everything to do with Actionbar titles, like sending an actionbar title.
##### Simple example actionbar functions
````java
void sendActionbarMessage(Player player, String message) {
  new ActionbarTitleObject(message).send(player);
}
````
##### Simple example event
````java
@EventHandler
public void onActionbarMessage(ActionbarEvent event) {
  if (true)
    event.setCancelled(true);
  else event.setCancelled(false);
}
````