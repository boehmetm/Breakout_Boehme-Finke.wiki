# Levels
The game currently only has a single level, so once the player either wins or loses, the game restarts with the exact same experience each time. There is no real sense of progression, and completing the level does not change the gameplay in any meaningful way. Because of this, the outcome of a game does not feel very rewarding. Implementing multiple levels that reset appropriately when the player loses would allow the game to feel more structured and goal-oriented. In addition, adding a scoring system that awards points for each block destroyed would give the player clear feedback on their performance and make the overall experience more engaging and replayable.


### Power Ups
Currently, all blocks in the game behave the same way and do not provide any additional effects when destroyed. This makes the gameplay very consistent, but also somewhat predictable over time. Introducing power-ups tied to specific blocks would add more variation and strategy to the game. When activated, these power-ups could temporarily affect elements such as the number of balls, paddle size, or ball speed. While this would require more complex state management and timing logic, it would make the gameplay more engaging and encourage the player to adapt to different situations during each run.


## Pause Screen
Currently, pausing the game simply freezes all movement on the screen, which functions correctly, but does not clearly communicate to the player that the game is paused. There is no visual indication or interface change to distinguish between active gameplay and a paused state. Adding a dedicated pause screen or overlay with text would make it obvious when the game is paused and improve the overall user experience.