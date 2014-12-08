# Title Object
`TitleObject.java` controls everything to do with the floating messages on your screen.

###### Simple example title functions
This will simply show a given title and subtitle on the players screen.
````java
void sendFloatingText(Player player, String title, String subtitle) {
  new TitleObject(title, subtitle).send(player);
}
````
This will show a given title (without a subtitle) on the players screen, with a given fade in, stay and fade out time.
````java
void sendFloatingText(Player player, String title, int fadeIn, int stay, int fadeOut) {
  new TitleObject(title, TitleObject.Position.TITLE).setFadeIn(fadeIn).setStay(stay).setFadeOut(fadeOut).send(player);
}
````
###### Simple example event
````java
@EventHandler
public void onTitleSend(TitleEvent event) {
  if (true)
    event.setCancelled(true);
  else event.setCancelled(false);
}
````