NOTE: This system will be changed in the future to allow for more fine control of the input system. There will no longer be pre-defined input names. Rather, creators will have the ability to create and use their own axes in any manner they choose. The current system is just designed to make it easier to test with.

The basic `Input` class is abstract and the engine is designed to be able to handle any type of input device you want to add in.

The only field this class contains is the `axes` which are a HashMap<String, Float>. These axes are what the engine uses to process input for use inside the game logic. Each 'axis' represents one control.

To implement different input devices, all you need is to extend the `Input` class and add in your own handling to affect the axes however is necessary.

The built-in axes are as follows:

'move': represents forward-backward movement. This should fall somewhere in the range of -1 to 1. 1 is full on forward movement and -1 is full on backward movement. The keyboard controls only use 0, 1, and -1. However, devices that supply some sort of analog movement control (like a joystick) use the full range based on their position.

'strafe': represents side-to-side movement. This works in a similar manner to the 'move' axis. Negative numbers represent leftward movement and positive represent rightward movement.

'jump': represents whether the 'jump' control is activated. Should be 0 for no jump and 1 for jump.

'sneak': represents whether the 'sneak' control is activated. Should be a 0 for no sneak and a 1 for sneak.

'rotate': represents rotation control around the y-axis. Negative numbers will rotate counter-clockwise and positive numbers rotate clockwise.

'look_x': represents camera movement in the x-axis. Negative numbers move counter-clockwise, positive numbers move clockwise.

'look_y': works similarly to 'look_x', but in the y-axis. Positive is up and negative is down.

'zoom': zooms in and out. Positive numbers zoom in and negatives zoom out.

'pitch': works similarly to 'rotate', but changes pitch, rather than yaw.