State is the central abstract class which is implemented for every type of collective event in the game. An example implementation of State is the [PlayState](https://github.com/sanjeev309/storklight/blob/master/core/src/com/studio/sanjeev/storklight/states/PlayState.java) which consists of everything playable in StorkLight.

Similary [MenuState](https://github.com/sanjeev309/storklight/blob/master/core/src/com/studio/sanjeev/storklight/states/MenuState.java) is the first splash screen shown when the game app is launched.

A State needs the following functions to be implemented in the class which implements State : `handleInput` , `update`, `render`, `dispose`

* `handleInput` method handles the input by the user.
* `update` method is called after rendering a frame and while preparing for the next frame rendering. This is where you keep your position update functions, kill check functions and score keeping code. You get the idea.
* `render` method decides what gets rendered, where and how. This is where you utilise the centralised SpriteBatch to do all the game rendering. Ideally, any processing other than rendering should not be included into this method, this impact the overall frame rate _go figure! ;)_. 
* `dispose` method takes care of disposing objects. Any object that you intend to reuse therefore not be disposed in a State implementation. For example in PlayState, disposing stage means the stage now being passed to GameStateManager is a _null_ object.