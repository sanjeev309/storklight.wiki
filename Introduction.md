StorkLight is built using LibGDX framework along with a custom Game State Manager, Parallax Background Scrolling, Custom Physics, Custom Collision Detection, Animated Sprites, States and so on.

A bird's eye view of StorkLight is as follows:

![StorkLight](http://i64.tinypic.com/2rgmjar.jpg)

[StorkLightGameClass](https://github.com/sanjeev309/storklight/blob/master/core/src/com/studio/sanjeev/storklight/StorkLightGameClass.java) is the main class of the game that implements ApplicationAdapter of LibGDX framework. The Game Class is responsible for initialising [GameStateManager](https://github.com/sanjeev309/storklight/blob/master/core/src/com/studio/sanjeev/storklight/states/GameStateManager.java), initialising Camera, ViewPort, Stage and pass them to the GameStateManager along with state to load. The GameClass also initilises world coordinates which are WIDTH X HEIGHT units. 