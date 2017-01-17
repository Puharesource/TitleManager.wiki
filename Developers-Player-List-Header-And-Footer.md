## Description
The player list header and footer is the header and footer shown above and underneath the player list, on the player's screen when holding the key `TAB` on their keyboard.

## Setting the header and footer
Without placeholders
```java
api.setHeader(player, "My header");
api.setFooter(player, "My footer");
```

With placeholders
```java
api.setHeaderWithPlaceholders(player, "My header");
api.setFooterWithPlaceholders(player, "My footer");
```

## Getting the header and footer values
```java
api.getHeader(player);
api.getFooter(player);
```