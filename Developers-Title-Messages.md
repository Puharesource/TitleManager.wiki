## Description
A title message is the message shown in the middle of a player's screen. A title consists of a title and a subtitle, both if which can be sent individually. Title messages' time shown on the screen is controlled by timings sent before the message is sent.

## Sending a title
Without placeholders
```java
api.sendTitle(player, "My message", fadeIn, stay, fadeOut);
```

With placeholders
```java
api.sendTitleWithPlaceholders(player, "My message", 10, 20, 10);
```

## Sending a subtitle
Without placeholders
```java
api.sendSubtitle(player, "My message");
```

With placeholders
```java
api.sendSubtitleWithPlaceholders(player, "My message");
```

## Clearing titles before their stay time is over
Individually
```java
api.clearTitle(player);
api.clearSubtitle(player);
```

At the same time
```java
api.clearTitles(player);
```