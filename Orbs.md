Collective Orbs in the game are of two types:

- Yellows  -> Collect
- Darks    -> Avoid

The Orbs collectively are implemented by CollectibleOrbs class which then has separate class for Yellows and Darks.

The mechanism for rendering both Yellows and Dark is exactly same except the variable used to control their number. This number namely ORB_COUNT and DARK_COUNT decides how many orbs are present in the game at the moment even though they might currently be out of frame.

StorkLight uses a very clever technique to render infinite number of orbs and darks without compromising the performance, floating point precision issues, large distances from origin etc. This is achieved by reusing the fixed number of orbs again in the game.

Whenever the stork collects an orb or an orb crosses the left boundary of the game (out of the screen), it is immediately rendered in a random coordinate in one of the fixed levels a random distance apart from the right edge of the game world. This creates the illusion of infinite number of orbs to the player without the complication  of actually implementing it.