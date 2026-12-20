# Weaponized UI

A self-contained HTML5 Canvas action-platformer. Open `index.html` directly in a modern browser; there are no build steps, external dependencies, network requests, image assets, or audio files.

## Controls

- Move: **A / D** or **← / →**
- Jump: **W**, **↑**, or **Space**
- Grab / drop the nearest physical UI prop: **E**
- Throw a held prop: **F** or **left click**
- Recall detached props: **R** (the on-screen recall control has a short cooldown; the keyboard recall remains an emergency-safe return)
- Pause / resume: **P** or **Escape**, only while the Pause Button is attached
- Restart the current level: **Backspace** or the on-screen **Restart** control
- Switch sectors at any time: click a level pill or press **1**, **2**, or **3**

## Sectors

1. **The Gap** — rip the Health Bar from the frame and place it across the spike pit.
2. **The Heist** — collect at least 300 score, carry the expanding Score Counter, and hold the pressure plate down.
3. **The Laser Hall** — use the Pause Button as a physical shield, then bridge the spike gap with the Health Bar.

The Health Bar is the player's live health stat and shrinks when damage is taken. Detached props leave dashed frame ghosts; any detached prop enables the small Naked Run speed bonus. The game uses delta-time-clamped physics and synthesized Web Audio effects.
