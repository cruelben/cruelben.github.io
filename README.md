# Cruelben · Digital Corner

Single-file pixel-art business card for Bruno "Cruelben" Benevolo. It shows a small pixel character at a retro computer in an 80s scene, and a big button that opens the GitHub profile.

**Folder:** `D:\lab_codes\io`
**File:** `index.html` (the whole project: HTML, CSS and JavaScript in one file)
**No build step, no server, no libraries.** It runs from `file://` or any static host (GitHub Pages).

---

## Overview

The page is a small landing / business-card page. It works on desktop and on smartphones (narrow layout, max width 640 px).

- Top: link to GitHub with avatar and brand "CRUELBEN / DIGITAL CORNER".
- Center: a 160×120 pixel-art canvas, scaled up with `image-rendering: pixelated`.
- Below the scene: a big cyan/azure glowing button **"Continue to GitHub ➜"** and the hint "Click to open my GitHub profile". Clicking the button (or the canvas, or pressing Enter/Space on it) opens `https://github.com/cruelben` after 0.45 s. During the wait the button text changes to "Opening GitHub…".
- Footer: Pac-Man animation line "2026 Bruno “Cruelben” Benevolo a boomer" (the `©` is replaced by Pac-Man).

There is no speech at all: the old `speechSynthesis` version was removed on request.

---

## File map

| Path | Role |
|------|------|
| `index.html` | Whole project: markup, CSS, two inline scripts (scene canvas + Pac-Man footer). |
| `README.md` | This document. |
| `prompt.txt` | Italian restart prompt for a new session. |

No external assets except the GitHub avatar image (`avatars.githubusercontent.com`) and the favicon from the same account. The page still works if the image fails to load.

---

## Page structure (HTML/CSS)

- `<head>`: viewport, theme color, description, favicon.
- CSS variables and rules:
  - body: deep blue-navy radial background with a faint cyan grid overlay (`body:before`) and a soft glow circle (`.glow`).
  - `.topbar`: centered link with mini avatar and brand text.
  - `.scene-frame`: responsive frame `width: min(100%, 560px)`, `aspect-ratio: 4/3`, rounded corners, cyan/azure border and glow, scanline overlay via `:after`.
  - `#scene`: the canvas, `image-rendering: pixelated`.
  - `.cta`: prominent cyan/azure gradient pill button with pulsing glow (`ctaPulse`), hover lift, disabled state while redirecting.
  - `.footer` / `.pac-line` / `.pac` / `.ghost`: centered footer line with absolutely positioned Pac-Man and ghost canvases (16×16 px).
  - Media query `max-width: 760px`: smaller paddings, brand, frame radius, button and footer font.
  - `prefers-reduced-motion`: only disables CSS animations/transitions. The canvas animations always run (see "Resolved bugs").
- Body: `.glow`, `main.page`, topbar link, `.stage` (frame + button + hint), footer, then the two scripts.

---

## First script: the pixel-art scene (`#scene`, 160×120)

All drawing uses `px(x, y, w, h, color)` which calls `ctx.fillRect` on integer pixels. A `requestAnimationFrame` loop calls `draw()` and increments `frame`.

### Background (`drawBackground`)
- Sky in 7 horizontal bands, from deep purple to pink.
- 30 twinkling stars in the top area (`STARS`, toggle between white and light blue).
- Sun centered at (80, 47), radius 18, yellow to orange to pink, with classic horizontal gap stripes.
- Pink horizon line at y = 65.
- Grid floor from y = 66: dark purple base, cyan perspective lines converging to (80, 66), and magenta horizontal lines scrolling toward the viewer.
- Vertical grid lines are static; horizontal lines move with `phase = (frame * 0.012) % 1`.

### Tron elements (`drawTron`)
- `drawTetris()`: 3 tiny tetromino pieces (T, L, S) in muted purple, cyan and pink. Each piece is 1 px per cell and falls slowly from the top to y = 63, then loops. Kept small and dim on purpose ("distant" look).
- `drawMCP()`: Master Control Program tower silhouette, stepped shape from y = 36 to the horizon, dark body, cyan circuit outlines, red pulsing eye (blinks every 35 frames).
- `drawBit()`: yellow/orange diamond (Bit) floating in the upper right sky.
- Two Recognizer ships (27×11 px arch shape, dark body, glow edges, two blinking red/pink lights):
  - `rx1` cyan, high in the sky, moving right to left (`frame * 0.6`, period 250 frames).
  - `rx2` violet, lower (passes behind the character), moving left to right (`frame * 0.45`, period 240 frames).
- Two Light Cycles on the grid floor with horizontal neon trails:
  - cyan, facing right, at y = 70.
  - orange, facing left, at y = 74.
- Draw order in `draw()`: `drawBackground()` → `drawTron()` → `tickCode()` → `drawCharacter()`.

### Monitor text (`tickCode` + `drawMonitor`)
- Fake code lines are arrays of pixel blocks, e.g. `[7,4,9,4]` = "word, gap, word…". There are 7 lines in `CODE`.
- The current line is typed block by block every 4 frames; after a line completes a 16-frame pause starts, then the next line begins. After the last line the screen clears and starts again.
- Up to 6 lines are visible (y = 63 + row × 3, x from 100). Completed lines are dim green `#00d688`; the line being typed is bright `#00ff9d`.
- A block cursor blinks every 18 frames.
- The monitor is a beige 80s CRT body at x = 94..134, y = 58..88, with dark screen, power LED and slot. It sits on the desk (desk top at y = 92).

### Character (`drawCharacter`)
Bruno in pixel art, seated at the desk (lightly zoomed `1.18×` inside the 160×120 scene to keep a compact business-card proportion):
- **Bald head** (no hair): rounded top row, skin tones, shiny highlight on top.
- Thick rectangular glasses with tinted lenses, frame highlight and static reflections.
- Eyes: pupils move left/center/right every 80 frames; blink every 250 frames (7 frames closed). A white glint sweeps across the left lens every 320 frames.
- Nose, small smile with corner pixels, jaw shading.
- **Short gray beard**: a few gray/white pixels along jaw and chin (kept on request, together with the bald head).
- Dark green hoodie with neon green strings.
- Slight head bob (`sin(frame*0.05)`).
- Arms and hands on the keyboard: steady palms while 3 individual fingers per hand press keys alternately (`lFinger` / `rFinger`) with subtle horizontal shifts (`lShift` / `rShift`), resting during line pauses (`pauseTimer > 0`), and lighting up the matching keys.
- Pink mug with rising steam (3 particles looping).
- Desk: purple top with pink highlight, two legs.

### Performance and motion
- Animation is frame-count driven (`frame`), so speed depends on the display refresh rate. Acceptable for this small scene.
- `prefers-reduced-motion` only affects CSS; the canvas always animates.

---

## Second script: Pac-Man footer

The footer markup contains `#pacLine` (role `img`, `aria-label` with the full text), a `#pac` canvas and `#pacText`. The script fills `#pacText` with one `<span>` per character of:

`2026 Bruno “Cruelben” Benevolo a boomer`

- **Pac-Man**: 16×16 canvas, yellow `#ffe600`, dark eye pixel; drawn pixel by pixel as a circle with a mouth wedge that opens and closes.
- **States**: `idle` (1.1 s, Pac-Man still at left, text full) → `run` (moves right at 70 px/s, chomps) → `caught` (0.7 s at the right end) → `wait` (0.9 s) → back to `idle` with text restored.
- **Eating**: each letter span is set to `visibility: hidden` once `x + 13 >= letter center`. Layout does not shift.
- **Ghosts**: 4 ghost canvases are created at runtime (red `#ff3b5c`, pink `#ff8ad8`, cyan `#2de2e6`, orange `#ff9f45`). They appear from the left behind Pac-Man with offsets 20 / 34 / 48 / 62 px, with wavy skirt animation and blue pupils looking right.
- In `caught` the ghost offsets shrink to 0, so the ghosts catch up to Pac-Man. In `wait`/`idle` they are hidden.
- `dt` is clamped to 50 ms per frame.

---

## Setup and usage

- Open `io/index.html` directly in a browser, or serve the folder with any static server (for example `python -m http.server 8765 --bind 127.0.0.1`).
- To publish, put `index.html` on GitHub Pages.
- To change the destination link, edit `GITHUB_URL` in the first script and the `href` values in the topbar.

---

## Resolved bugs and important notes

- **Old avatar page replaced.** The first version was a wireframe face talking with `speechSynthesis` and then redirecting. All speech code and the talk button were removed. Do not reintroduce speech unless requested.
- **Floating face left the canvas.** The second version drifted and bounced inside the canvas; it was later replaced entirely by the pixel scene.
- **Bald character.** Hair was removed on request; the gray/white beard must remain.
- **Footer text** is now only `© 2026 Bruno “Cruelben” Benevolo a boomer`, centered on desktop and mobile.
- **Pac-Man did not move** in the user's browser. Cause: the script returned early when `prefers-reduced-motion: reduce` was active. That check was removed; animation always runs now.
- **Screenshots do not prove motion.** The preview panel pauses `requestAnimationFrame` when hidden, so verify animation logic by simulation or directly in a visible browser.
- `year` span was removed from the footer; the year is now plain text `2026` inside the Pac-Man text string in the script. If the year must change, update the string `full` in the second script.

---

## Pending / possible future work

- If the year should update automatically, rebuild the footer string from `new Date().getFullYear()` instead of the fixed `2026`.
- Optional: normalize animation speed with real delta time (`performance.now`) instead of frame count.
