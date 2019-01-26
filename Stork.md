The stork is the user controllable sprite in the game. The stork is animated using the animation class in core/sprites/Animation.

The animation is implemented using the classic method of consecutive frames extracted from a single image.
Since the size of each animation frame of stork is 150 x 100 with a total of 6 frames, the original image size is (150 x 6, 100 x 6) i.e. (900,100)

The stork image frame at the time of this wiki is as shown:

![stork main frame](https://i.imgur.com/dK6PfyR.png)

Therefore any design updates for stork has to be done to this global animation frame while feeding the number of frames in the animation class.

The stork is the most active sprite in the game involving an entire physics emulation behind it for the gravity effect. The Physics controls are part of the Stork Class also implementing touch impulse response and setting boundary constraints for the stork to follow. 

Also, important fact to notice is that the stork does not really move forward but the orbs coming closer and the background scrolling produce this illusion of horizontal movement.