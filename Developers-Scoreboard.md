## Description
The scoreboard is the sidebar shown on the right side of the player's screen. The scoreboard is made of a title and 1 to 15 lines of text. If there are no values (the 1-15 lines of text), then the scoreboard won't be shown.

**NOTE:**  
1. If the text of a value is the same as another, those two will merge. (**FIX:** Use color codes behind the message to make it unique)  
2. The title can only be a maximum of 32 characters long (color codes included).  
3. The values can only be a maximum of 42 characters long (color codes included).  

## Giving the player a scoreboard
The scoreboard won't be shown before values are added to it.  

```java
api.giveScoreboard(player);
```

## Checking if the player has a scoreboard already
```java
api.hasScoreboard(player);
```

## Removing scoreboard from player
```java
api.removeScoreboard(player);
```

## Scoreboard title
Setting without placeholders
```java
api.setScoreboardTitle(player, "My title");
```

Setting with placeholders
```java
api.setScoreboardTitleWithPlaceholders(player, "My title");
```

Getting
```java
api.getScoreboardTitle(player);
```

## Scoreboard value
The index is a number from 1 through 15.  

Setting without placeholders
```java
api.setScoreboardValue(player, index, "My value");
```

Setting with placeholders
```java
api.setScoreboardValueWithPlaceholders(player, 1, "My value");
```

Getting
```java
api.getScoreboardValue(player, index);
```

Removing
```java
api.removeScoreboardValue(player, index);
```