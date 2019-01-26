StorkLight implements a custom background using a parallax effect. The effect is implemented using LibGDX's Stage object which implements the parallax background as an Actor to the stage. For more details on stage and actor concept, refer LibGDX's official documentation.

The parallax effect is achieved by loading,layering ,mirroring and repeating a set of png images stored and accessed from Android/asset directory. It is crucial that the images are in png so that their alpha channel makes the upper portion of the image see-through thus making the layer behind visible. Similarly the starry night background is stretched across the entire screen as it is the last layer.

![StorkLight Parallax Background](https://imgur.com/eGa7t7R.gif)


For parallax background, attention has to be paid in the order of rendering. Sprite elements like Stork and orbs have to be rendered after the background to avoid occlusions.

Wondering how the shimmering stars in the background are implemented? They are not, that is just a rendering glitch.