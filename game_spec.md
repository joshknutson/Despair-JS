# Game Specification: Visuals & Logic

## 1. Aesthetic (Macintosh System 7)
- Resolution: 640x480 (scaled for modern browsers).
- Palette: High-contrast Black and White (or 16-color grayscale).
- Rendering: Set `antialias: false` and `roundPixels: true` to maintain sharp pixel art.
- UI: Use a "Windowed" look similar to old Mac OS windows.

## 2. The Environment
- A play area with a "Cloud" or "Heaven" at the top where NPCs (Souls) appear.
- A "Pit" at the bottom filled with spikes.
- Floating platforms (ledges) that NPCs can bounce off or land on.

## 3. The NPCs (The Souls)
- Appearance: Simple 8-bit human sprites.
- Physics: High gravity. They should tumble and rotate realistically when hitting ledges.
- Spawning: Random intervals from the top of the screen.