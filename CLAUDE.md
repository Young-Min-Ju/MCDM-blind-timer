# CLAUDE.md

## Project Overview

MCDM Poker Blind Timer — a standalone, zero-dependency poker blind timer for tournament use. The entire application is a single HTML file that runs directly in any modern browser with no build step, no server, and no package manager.

## Repository Structure

```
/
├── index.html                        # Main application (HTML + CSS + JS, single-file)
├── MCDM poker blind timer.html       # Duplicate copy of index.html
├── mcdm.jpg                          # Poker-themed image displayed in the UI
└── CLAUDE.md                         # This file
```

There are no subdirectories, no `package.json`, no config files, and no build tooling.

## Tech Stack

- **HTML5** — markup and layout
- **CSS3** — embedded in `<style>` within `index.html`
- **Vanilla JavaScript** — embedded in `<script>` within `index.html`
- **No frameworks, libraries, or dependencies**
- **No build tools** (no Vite, Webpack, npm, etc.)

## How to Run

Open `index.html` in a web browser. No build or install step is required.

## Application Architecture

All code lives in `index.html` (~235 lines). The file has three sections:

### 1. CSS (lines 5–92)

Embedded `<style>` block. Dark theme (`#1c1c1c` / `#252525`) with gold accents (`#ffd700`). Flexbox-based two-column layout: left section for timer/controls/blind table, right section for image and prize pool.

### 2. HTML (lines 94–117)

Minimal markup with semantic IDs:
- `#timer` — countdown display (starts at `12:00`)
- `#blind-level` — current blind level text
- `#blind-structure` — table of all blind levels
- `#start-stop` / `#reset` — control buttons
- `#prize-pool` — prize distribution section

### 3. JavaScript (lines 119–233)

#### State (global variables)
| Variable          | Type    | Purpose                              |
|-------------------|---------|--------------------------------------|
| `startTime`       | number  | `Date.now()` timestamp of round start |
| `timerInterval`   | number  | `setInterval` ID                     |
| `isRunning`       | boolean | Whether the timer is currently active |
| `blindLevelIndex` | number  | Index into `blindLevels` array (0–5) |

#### Constants
- `blindLevels` — array of 6 objects `{ small, big }` ranging from 500/1000 to 10000/20000
- `blindDuration` — 720 seconds (12 minutes per level)
- `participants` — array of 4 participant objects `{ name, prize }` (Korean names)

#### Key Functions
| Function                 | Purpose                                                  |
|--------------------------|----------------------------------------------------------|
| `startTimer()`           | Records start time, begins 1-second interval             |
| `stopTimer()`            | Clears interval, pauses countdown                        |
| `resetTimer()`           | Stops timer, resets to level 0 and 12:00                 |
| `updateTimer()`          | Calculates remaining time, advances level if expired     |
| `updateBlindLevel()`     | Updates the blind level display text                     |
| `displayBlindStructure()`| Renders the blind level table rows                       |
| `displayPrizePool()`     | Renders the prize pool section with totals               |
| `padZero(number)`        | Formats a number with leading zero for time display      |

#### Timer Logic
The timer uses `Date.now()` for elapsed-time calculation (not decrement-based), making it drift-resistant. When a round expires, `blindLevelIndex` advances. When all 6 levels complete, the timer resets to level 0.

## Code Conventions

- **Naming**: camelCase for JS variables and functions; kebab-case for CSS IDs/classes
- **DOM access**: `getElementById()` / `querySelector()`
- **State management**: simple module-level global variables (no framework)
- **HTML generation**: template literals with `.innerHTML`
- **No modules/imports**: everything is in a single script block

## Testing

There is no test framework or automated tests. To verify changes, open `index.html` in a browser and manually confirm:
1. Timer starts, stops, and resets correctly
2. Blind levels advance every 12 minutes
3. Blind structure table renders all 6 levels
4. Prize pool totals and names display correctly

## Known Considerations

- `MCDM poker blind timer.html` is a duplicate of `index.html` — any changes to one should be mirrored to the other, or the duplicate should be removed.
- Participant names are in Korean and may display as mojibake in terminals that don't support UTF-8.
- The `mcdm.jpg` image is referenced by relative path — it must remain in the same directory as the HTML file.
- There is no `.gitignore` file in the repository.
