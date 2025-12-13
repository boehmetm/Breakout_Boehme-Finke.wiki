# Controls
* SW 0: When flipped up, the screen turns on, displaying the game, beginning with it showing the start screen. 
* SW 1: While the game is running, flipping this switch pauses all movement on the screen. The ball and paddle do not move. 
* Key 0: When pressed during gameplay or at any point, the game resets and displays the start screen.
* Key 1: When on the start screen, this button moves the player to the play screen showing the ball and blocks. 
* Key 2: This button moves the paddle to the right during gameplay.
* Key 3: This button moves the paddle to the left during gameplay

# vga_driver_memory.v
### Ball

***


### Blocks

***

This section describes how blocks are implemented in the project. It explains how blocks are generated, how they are rendered with correct colors, how collisions with the ball are detected, and how blocks are removed from the display after collisions occur.

Each block in the game is represented logically using stored parameters. The data associated with each block includes:
* Horizontal position (x-coordinate)
* Vertical position (y-coordinate)
* Block width and height
* Color value (RGB)
* Active status 
The active status determines whether the block currently exists in the game.

Blocks are generated at the start of the game or after a system reset. Their positions are determined using predefined row and column locations, forming a grid at top of the screen. Block coordinates are calculated using fixed spacing values.

Color values are assigned during generation. Blocks in the same row share the same color. Once initialized, block positions and colors remain constant unless the game is reset.

Collision detection is performed at clock cycle. The system checks for overlap between the ball’s bounding box and the bounding box of each active block.
A collision is detected when the horizontal and vertical ranges of the ball and a block overlap simultaneously. Only active blocks are considered during this process. When a collision between the ball and a block is detected, the corresponding block’s active status is cleared. Clearing this removes the block from further collision checks and prevents it from being rendered on subsequent frames. The block ceases to be drawn when the active status is off. 

Once a block is deactivated, it remains inactive until a system reset or a new game is initiated. This prevents blocks from reappearing unexpectedly and maintains consistent game state behavior.


### Paddle

***

This section explains the design and operation of the paddle in the project. It describes how the paddle is defined, how it moves in response to user input, how it is rendered on the screen, how boundary limits are enforced, and how it interacts with the ball during gameplay.

The paddle is implemented as a logical object defined by a small set of stored parameters:
* Horizontal position (x-coordinate)
* Vertical position (y-coordinate)
* Paddle width
* Paddle height
* Movement speed
* Color value (RGB)
The vertical position of the paddle is typically fixed near the bottom of the screen, while only the horizontal position changes during gameplay.

At system reset or game start, the paddle is initialized to the center of the screen. The paddle’s size and color are assigned fixed values that remain constant throughout the game.

Paddle movement is controlled by user input through the push buttons. The input signals are sampled at the game update rate.
Movement logic follows these steps:
* If the left input is detected, the paddle’s x-position is decreased by a fixed amount
* If the right input is detected, the paddle’s x-position is increased by a fixed amount
* If no input is asserted, the paddle remains stationary
Movement speed is controlled by adjusting the amount the position changes per update cycle.

To prevent the paddle from moving offscreen, boundary checks are applied after each movement update.
These checks ensure that:
* The paddle’s left edge does not move past the left edge of the screen
* The paddle’s right edge does not move past the right edge of the screen
If a movement would cause the paddle to exceed a boundary, the position is clamped to the nearest valid value.

During rendering, the paddle is drawn using the same pixel-based approach as other game objects.
For each pixel produced by the VGA:
* The system checks whether the pixel lies within the paddle’s rectangular area
* If the pixel is within the paddle boundaries, the VGA color outputs are driven with the paddle’s assigned color
* If not, rendering logic continues to check other objects or the background
Rendering priority ensures that the paddle appears above the background but below higher-priority objects such as the ball, if applicable.

Collision detection between the paddle and the ball is performed at the game clocks.
The system checks for overlap between:
* The horizontal range of the paddle and the ball
* The vertical range of the paddle and the ball
When overlap occurs, a collision is detected.

Upon detecting a collision:
* The ball’s vertical direction is reversed so that it moves upward
* The ball’s position is adjusted slightly to prevent repeated collisions in consecutive cycles
The horizontal velocity of the ball is modified based on the point of contact along the paddle’s width


### Frame

# title.v

# start_screen.v

# game_end_screen.v

# win_screen.v

# vga_driver.v