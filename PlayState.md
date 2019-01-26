PlayState is the main playable game class that implements abstract class state. A structural view of all the classes that PlayState comprises of is as follows: 

![Image](https://i.imgur.com/XcGfIwl.png)

The PlayState is loaded when a user intends to begin the gameplay by transitioning from MenuState.

PlayState is the class where the main game resides therefore any tweak to the main gameplay has to be done in PlayState or other dependent classes.