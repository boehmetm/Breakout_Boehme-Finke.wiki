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
This section describes the design and behavior of the ball in a the project. It explains how the ball is initialized, how it moves across the screen, how collisions are detected, how its direction changes upon impact, and how it is rendered during gameplay.

The ball is represented as a logical object defined by the following parameters:
* Horizontal position (x-coordinate)
* Vertical position (y-coordinate)
* Ball size (radius or width/height)
* Horizontal velocity
* Vertical velocity
* Color value (RGB)
These parameters are stored in registers and updated during the game logic cycle.

At system reset or game start, the ball is placed at a predefined location, the center of the screen. Initial velocity values are assigned so that the ball begins moving immediately when gameplay starts.
The direction and speed of the ball remain consistent unless modified by collision events.

Ball movement is updated at a fixed game update rate rather than at the VGA pixel clock. During each update cycle:
* The horizontal position is updated by adding the horizontal velocity
* The vertical position is updated by adding the vertical velocity
This ensures smooth and predictable motion across the screen.

To keep the ball within the visible display area, boundary checks are performed after each position update.
The following conditions are enforced:
* Collision with the left or right screen edge reverses the horizontal velocity
* Collision with the top screen edge reverses the vertical velocity
The bottom screen edge is typically handled differently, where this triggers the game over screen. 

Collision detection between the ball and paddle is performed by comparing their rectangular bounding regions.
A collision is detected when:
* The ball’s horizontal range overlaps the paddle’s horizontal range
* The ball’s vertical range overlaps the paddle’s vertical range
When a collision occurs, the ball’s vertical velocity is reversed so that the ball moves upward. The ball’s position may also be adjusted slightly to prevent repeated collisions in consecutive cycles.

The ball is also checked for collisions with each active block in the game.
For each block:
* The ball’s bounding region is compared against the block’s bounding region
* Only blocks with an active status are considered
When a collision is detected:
* The block is deactivated
* The ball’s vertical direction is reversed
* Optional score updates may occur

During VGA rendering, the ball is drawn by checking whether the current pixel lies within the ball’s defined region.
If the pixel is within the ball’s area:
* The VGA color outputs are driven using the ball’s color values
* The ball is rendered with priority over blocks and the paddle to ensure visibility
If the pixel does not fall within the ball’s region, rendering logic proceeds to other objects or the background.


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

***


# title.v


# start_screen.v
This file takes the letters from the title.v file


# game_end_screen.v

# win_screen.v

# vga_driver.v