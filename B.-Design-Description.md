# Controls
* SW 0: When flipped up, the screen turns on, displaying the game, beginning with it showing the start screen. 
* SW 1: While the game is running, flipping this switch pauses all movement on the screen. The ball and paddle do not move. 
* Key 0: When pressed during gameplay or at any point, the game resets and displays the start screen.
* Key 1: When on the start screen, this button moves the player to the play screen showing the ball and blocks. 
* Key 2: This button moves the paddle to the right during gameplay.
* Key 3: This button moves the paddle to the left during gameplay

# vga_driver_memory.v
### Pause
This section describes the implementation of the pause function in the Verilog. The pause switch allows the user to stop gameplay without resetting the game state. When paused, all the physics of the frame are frozen, while the current screen remains visible and unchanged.

The pause feature is controlled by a physical switch on the board. When the switch is low, the game runs normally, when the switch high, the game is paused.

All the game physics are synchronized to the VGA using frame tick logic, meaning the game state updates only occur on frame_tick, ensuring one update per video frame. Inside the frame update block, the pause logic conditionally disables the movement updates. When switch one is high, the paddle position will not update, the ball position and velocity will not update, and the block states remain unchanged. 

When the game is not paused, paddle movement is controlled by the push buttons. When paused, the paddle update logic is skipped entirely. The paddle remains stationary, preserving its last position. 

Under normal conditions, the ball position is updated each frame. Wall collisions and boundary checks are also processed during this time. When paused, the ball position or velocity registers are not modified, and no collision detection or response occurs. As a result, the ball appears frozen in place. 

The pause switch does not affect rendering. The VGA logic continues to draw the frame, paddle, ball, and the blocks in their current state. Since all the positions are held constant, the display appears frozen, which indicates that the game is paused. 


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
This section explains how the frame is rendered and displayed using the VGA in the Verilog. It describes how the frame is not only a visible boundary but also a physical constraint for the gameplay. The frame defines the playable area for the game and ensures consistent interaction between rendering and game physics. 

The frame is defined using compile-time parameters that specify its width, height, and border thickness. These parameters create a rectangular playfield with a visible border of a fixed thickness. To ensure the frame appears within the visible VGA region, the design defines minimum and maximum active pixel coordinates. Using these limits, the top-left corner of the frame is computed so that the frame is centered within the active display region. At reset, these values are loaded into registers, which ensures the position is fixed and stable during gameplay. 

During rendering, each pixel's coordinates are compared against the frame boundaries, and only pixels inside this rectangle are considered part of the game area. The frame border is drawn by identifying pixels that lie within the border thickness along the edges of the rectangle, and these pixels are then assigned the frame color. All other pixels inside the frame are reserved for gameplay elements such as the ball, paddle, and blocks.

To prevent the ball from overlapping the frame border, inner boundary limits are calculated by offsetting the frame edges by both the border thickness and the ball radius. These limits define the maximum and minimum positions allowed for the center of the ball. The ball’s direction is reversed when it reaches the inner boundaries, which ensures the ball bounces cleaning off the top, left, and right edges. The bottom edge of the frame acts as a game over state, so when the ball crosses this boundary, the game transitions to the lose screen. 
***


# title.v
The title module is responsible for generating the pixel data used to display text and symbols on the screen. It stores small monochrome character bitmaps that are used for on-screen messages such as titles, labels, numbers, and status information throughout the game.

The module contains a font lookup table that holds an 8×8 pixel bitmap for each supported ASCII character. Each character is stored as eight 8-bit rows, where each bit represents whether a pixel in that row should be on or off. These bit patterns are manually defined in the initialization block, allowing full control over how each character and symbol appears on the VGA display.

During operation, the ascii input selects which character is being drawn, while the row input selects which row of that character’s bitmap is currently needed. On each clock cycle, the module outputs the corresponding 8-bit pixel row through the pixels signal. Other parts of the design use this output to determine which pixels should be lit on the screen.

Overall, this module acts as a compact font storage and lookup system, allowing the game to render readable text without requiring complex graphics logic or large image resources.

# start_screen.v
<img width="300" height="300" alt="START" src="https://github.com/user-attachments/assets/0098f483-227a-4df9-92fa-0d421600906f" /> (Image description can be found on 'E. Images and Video' tab)

The start_screen module is responsible for drawing the game’s start screen graphics and text to the VGA display. It determines the color of each pixel based on the current screen coordinates and whether the start screen should be visible. When enabled, the module displays a centered “BREAKOUT” title along with several lines of control instructions for the player.

This module uses fixed screen positions and scaling parameters to place and size text elements consistently on a 640×480 display. The large title text is drawn using scaled character bitmaps, while the instruction lines are rendered at normal size. Character pixel data is retrieved from the title font module, which provides the bitmap rows for each ASCII character.

For each pixel, the module checks whether the current (x, y) position falls within the bounds of any text element and whether the corresponding font bit is set. If so, it outputs the foreground color; otherwise, it displays the background color. By handling all layout and rendering logic internally, this module cleanly encapsulates the visual design of the start screen and keeps screen-specific drawing separate from the rest of the game logic.


# game_end_screen.v
<img width="300" height="300" alt="PLAY AGAIN?" src="https://github.com/user-attachments/assets/91ddaaa3-4c83-4401-a373-3b38ea8df52f" />(Image description can be found on 'E. Images and Video' tab)

The game_end_screen module controls the visual output of the game’s end screen on the VGA display. When enabled, it renders a centered message prompting the player to restart the game, along with a short instruction indicating which key to press to play again. The module determines the color of each pixel based on the current screen coordinates and whether the end screen should be shown.

This module uses predefined screen dimensions and layout parameters to center text elements on a 640×480 display. The main “PLAY AGAIN?” title is drawn using scaled character bitmaps to make it stand out, while the restart instruction is rendered at normal size below the title. Character pixel data is obtained from the shared title font module, which outputs an 8-bit bitmap row for a given ASCII character and row index.

For each pixel, the module calculates which character and which row of that character should be displayed based on the current (x, y) position. If the corresponding font bit is set, the foreground color is output; otherwise, the background color is used. By handling all positioning, scaling, and pixel-level drawing internally, this module cleanly encapsulates the logic needed to display the game’s end screen and keeps user-interface rendering separate from the main game logic.

# win_screen.v
<img width="300" height="300" alt="YOU WIN" src="https://github.com/user-attachments/assets/f4020f51-d078-4487-821f-c3538c038199" /> (Image description can be found on 'E. Images and Video' tab)

The win_screen module controls the VGA output shown when the player successfully completes the game. When enabled, it displays a centered “YOU WIN!” message along with a large smiley graphic to visually reinforce the win state. The module determines the color of each pixel based on the current screen coordinates and whether the win screen should be active.

The design uses a fixed 640×480 VGA resolution and calculates positions so that all elements are centered on the screen. The “YOU WIN!” text is drawn using scaled character bitmaps obtained from the shared title font module, allowing the text to appear larger and more prominent. Each letter is rendered individually by checking the corresponding bit in the font row for the current pixel location.

Below the text, the module renders a simple 8×8 smiley face that is manually defined as a bitmap and scaled up to make it clearly visible. The smiley is drawn using the same pixel-by-pixel approach as the text, ensuring consistent rendering behavior.

Overall, this module encapsulates all logic required to display the game’s win screen, combining text and simple graphics while keeping the rendering separate from the core game logic.

# vga_driver.v
The vga_driver module generates the timing signals required to drive a 640×480 VGA display. It keeps track of the current pixel location using horizontal and vertical counters and controls when pixels are drawn versus when the screen is blanked. Accurate timing is essential, since any errors in synchronization can cause display issues.

The design follows standard VGA timing adapted for use on the DE1-SoC board. The module divides the input clock to create a VGA clock and advances the pixel counters at the correct rate. It generates the horizontal and vertical synchronization signals as well as control signals that define the visible drawing region.

Outputs such as active_pixels, VGA_BLANK_N, and the current pixel coordinates (xPixel and yPixel) are used by other modules to determine when and where to draw graphics. By handling all VGA timing internally, this module allows the rest of the project to focus on game logic and rendering rather than display control.