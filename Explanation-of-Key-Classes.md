## `Paddle` Class

The `Paddle` class represents the player’s paddle, allowing for movement and collision detection.

- **Attributes**: Width, height, speed, color.
- **Update Method**: Detects if the left or right arrow keys are pressed and moves the paddle accordingly, while keeping it within screen boundaries.

## `Ball` Class

The `Ball` class represents the bouncing ball.

- **Attributes**: Radius, speed, color.
- **Update Method**: Moves the ball and checks for collisions with the edges of the screen to bounce off walls.
- **Collision Method**: Determines if the ball hits another object and changes its direction accordingly.

## `Brick` Class

The `Brick` class represents a breakable brick.

- **Attributes**: Width, height, color.
- **Destroy Method**: Removes the brick from the game when hit by the ball.
