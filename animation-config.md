# Animation Configuration Examples
The animations are located under `plugins/TitleManager/animations/`

## Examples

![Example animation](http://i.imgur.com/KFgC8V1.gif)

### left-to-right.txt
````
[0;5;0]&7&b-&7---------
[0;2;0]&7-&b-&7--------
[0;2;0]&7--&b-&7-------
[0;2;0]&7---&b-&7------
[0;2;0]&7----&b-&7-----
[0;2;0]&7-----&b-&7----
[0;2;0]&7------&b-&7---
[0;2;0]&7-------&b-&7--
[0;2;0]&7--------&b-&7-
[0;5;0]&7---------&b-&7
[0;2;0]&7--------&b-&7-
[0;2;0]&7-------&b-&7--
[0;2;0]&7------&b-&7---
[0;2;0]&7-----&b-&7----
[0;2;0]&7----&b-&7-----
[0;2;0]&7---&b-&7------
[0;2;0]&7--&b-&7-------
[0;2;0]&7-&b-&7--------
````

### right-to-left.txt
````
[0;5;0]&7---------&b-&7
[0;2;0]&7--------&b-&7-
[0;2;0]&7-------&b-&7--
[0;2;0]&7------&b-&7---
[0;2;0]&7-----&b-&7----
[0;2;0]&7----&b-&7-----
[0;2;0]&7---&b-&7------
[0;2;0]&7--&b-&7-------
[0;2;0]&7-&b-&7--------
[0;5;0]&7&b-&7---------
[0;2;0]&7-&b-&7--------
[0;2;0]&7--&b-&7-------
[0;2;0]&7---&b-&7------
[0;2;0]&7----&b-&7-----
[0;2;0]&7-----&b-&7----
[0;2;0]&7------&b-&7---
[0;2;0]&7-------&b-&7--
[0;2;0]&7--------&b-&7-
````

#### Naming
The name of the animation is given by whatever comes before `.txt` in the file name.

#### Timings

All lines (frames) in an animation start with `[fadeIn;stay;fadeOut]`

Here's what these values do for each type of animation:
* **fadeIn**
  * **Hovering title animation** - The amount of ticks it takes for the title to fade into view.
  * **Actionbar title** - This does the same as stay.
  * **Tabmenu title** - This does the same as stay.
* **stay**
  * **Hovering title animation** - The amount of ticks the title stays on screen.
  * **Actionbar title** - The amount of ticks the title stays on screen.
  * **Tabmenu title** - The amount of ticks the title stays on screen.
* **fadeOut**
  * **Hovering title animation** - The amount of ticks it takes for the title to fade out of view.
  * **Actionbar title** - This does the same as stay.
  * **Tabmenu title** - This does the same as stay.