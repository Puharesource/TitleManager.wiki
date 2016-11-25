# Animation Configuration Examples
The animations are located in the TitleManager plugin folder located in `plugins/TitleManager/animations.yml` file.
The default `animations.yml` looks as follows:
````yaml
test1:
  frames:
  - '[5;5;0]&b&d-&b---------'
  - '[0;2;0]&b-&d-&b--------'
  - '[0;2;0]&b--&d-&b-------'
  - '[0;2;0]&b---&d-&b------'
  - '[0;2;0]&b----&d-&b-----'
  - '[0;2;0]&b-----&d-&b----'
  - '[0;2;0]&b------&d-&b---'
  - '[0;2;0]&b-------&d-&b--'
  - '[0;2;0]&b--------&d-&b-'
  - '[0;5;0]&b---------&d-&b'
  - '[0;2;0]&b--------&d-&b-'
  - '[0;2;0]&b-------&d-&b--'
  - '[0;2;0]&b------&d-&b---'
  - '[0;2;0]&b-----&d-&b----'
  - '[0;2;0]&b----&d-&b-----'
  - '[0;2;0]&b---&d-&b------'
  - '[0;2;0]&b--&d-&b-------'
  - '[0;2;0]&b-&d-&b--------'
  - '[0;5;5]&b&d-&b---------'
test2:
  frames:
  - '[5;5;0]&b---------&d-&b'
  - '[0;2;0]&b--------&d-&b-'
  - '[0;2;0]&b-------&d-&b--'
  - '[0;2;0]&b------&d-&b---'
  - '[0;2;0]&b-----&d-&b----'
  - '[0;2;0]&b----&d-&b-----'
  - '[0;2;0]&b---&d-&b------'
  - '[0;2;0]&b--&d-&b-------'
  - '[0;2;0]&b-&d-&b--------'
  - '[0;5;0]&b&d-&b---------'
  - '[0;2;0]&b-&d-&b--------'
  - '[0;2;0]&b--&d-&b-------'
  - '[0;2;0]&b---&d-&b------'
  - '[0;2;0]&b----&d-&b-----'
  - '[0;2;0]&b-----&d-&b----'
  - '[0;2;0]&b------&d-&b---'
  - '[0;2;0]&b-------&d-&b--'
  - '[0;2;0]&b--------&d-&b-'
  - '[0;5;5]&b---------&d-&b'
````
The animations are setup by multiple things, these things are: The animation name, the frames, and the timings for each frame.

* **test1/test2** - Are 2 custom animations, they define the names for the animations.
 * **frames** - Each line starts with a timing and the text afterwards.

### The timings

Timings are in front of each frame. They look as followed:

`[fadeIn;stay;fadeOut]`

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

#### Example
![Example animation](http://i.imgur.com/KFgC8V1.gif)