Create a small snake-style game as a single self-contained HTML file
(HTML, CSS, and JavaScript all in one file, with no external libraries or assets).

**Core gameplay**
- Use an HTML5 <canvas> with a grid (e.g., 20x20 cells).
- The snake moves continuously in its current direction and grows by one segment each time it eats food.
- Food spawns at a random empty cell.
- The game ends if the snake hits a wall or itself.
- Track the current score and a high score (saved in localStorage).

**Controls**
- Arrow keys and WASD to steer.
- Prevent instant 180° reversals.
- Space bar to pause/resume.
- Add on-screen touch controls or swipe support for mobile.

**UI / Screens**
- A start screen with the title and a "Press any key to start" prompt.
- A game over screen showing the final score and a "Press Enter to restart" prompt.
- A score display above the canvas.

**Visuals**
- A clean, modern look with a dark background and a neon or retro color palette.
- A slightly distinct head color for the snake, with rounded or inset segments.
- A subtle grid or checkerboard background.
- Center the game in the browser window and make it responsive.

**Polish**
- Gradually increase speed as the score goes up.
- Simple sound effects using the Web Audio API (eat, game over), with a mute toggle.
- Use requestAnimationFrame or a fixed-timestep loop for smooth, consistent movement.

**Code quality**
- Well-organized, commented code with clear sections (state, input, update, render).
- Constants at the top for easy tweaking (grid size, speed, colors).

**Twist (pick one):**
- Add a power-up that appears occasionally (e.g., a golden apple worth 5 points, or a slow-motion pickup).

Output only the complete HTML file in a single code block.
