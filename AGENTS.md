# AGENTS.md

Children's game collection. Open `index.html` in browser — no build step or server needed.

## Toolchain
- **Language**: Vanilla HTML / CSS / JS — no frameworks, bundlers, or package manager.
- **Dev workflow**: Edit any `.html` file and refresh browser. No build, lint, test, or typecheck commands.
- **No server required**: Works by opening the file directly.

## Project structure
| Path | Purpose |
|------|---------|
| `index.html` | Hub / portal — tab navigation to all 3 games via iframes, plus home page with game cards and course reflection |
| `memory.html` | Memory card matching game (emoji themes, 3 grid sizes) |
| `math.html` | Math quiz game — addition & subtraction with visual emoji counters |
| `puzzle.html` | Sliding number puzzle (3×3 / 4×4) |
| `readme.md` | User-facing game instructions (Chinese) |

## Conventions
- Each game is a self-contained `.html` file with everything inline. The hub (`index.html`) embeds them via `<iframe>`.
- **Memory game** (`memory.html`): Emoji-based theme system in the `THEMES` object. Difficulty grid sizes in the `DIFFICULTY` object.
- **Math game** (`math.html`): Number ranges and operators per difficulty in the `DIFFICULTY` object. Emoji counters shown on easy mode.
- **Puzzle game** (`puzzle.html`): Grid sizes 3 and 4. Board shuffled by simulating random moves (guarantees solvability).
