# Game Mechanics: God Powers & Scoring

## 1. Player Interaction (The Cursor)
The player’s mouse cursor is the primary tool. 
- **The Bucket:** A physics-enabled container attached to the mouse. Catching a soul in the bucket "saves" them.
- **The Wind (Left Click):** Holding the button creates a gust of wind that pushes NPCs away from the cursor.
- **Lightning (Right Click/Space):** A targeted strike that destroys an NPC or clears an obstacle.

## 2. Physics Rules
- Use a physics engine (Matter.js preferred) to handle "Circle" or "Box" collisions for the souls.
- Souls should have a high 'restitution' (bounciness) so they juggle around the screen.

## 3. Scoring & Progression
- **Saved:** +10 points when a soul stays in the bucket for 2 seconds or reaches a "Safety Zone."
- **Lost:** -5 points when a soul hits the spikes at the bottom.
- **Difficulty:** Increase spawn rate and gravity as the score increases.

## 4. Initial Prompt for AI
"Based on the attached markdown files, create a single-page 'Despair' clone using Phaser.js. Start by implementing the falling NPCs, the spike floor, and the mouse-controlled bucket."