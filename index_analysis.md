# Hexa Lines - index.html Code Analysis

A detailed line-by-line analysis of the Hexa Lines game implementation.

---

## File Overview

**File:** `index.html`  
**Total Lines:** 481  
**Framework:** Phaser 3.60.0  
**Game Type:** Hexagonal grid-based ball matching puzzle game

---

## HTML Structure (Lines 1-22)

| Line(s) | Code | Analysis |
|---------|------|----------|
| 1 | `<!DOCTYPE html>` | HTML5 document type declaration |
| 2 | `<html lang="en">` | Root HTML element with English language |
| 3-5 | `<head>` with meta tags | Sets charset to UTF-8, viewport for responsive design, disables user scaling |
| 6 | `<title>Hexa Lines</title>` | Browser tab title |
| 7 | Phaser CDN script | Loads Phaser 3.60.0 game engine from jsdelivr CDN |
| 8-21 | `<style>` block | CSS styling: dark body background (#1a1a1a), centers content, adds shadow to canvas |

---

## Game Configuration (Lines 26-44)

| Line(s) | Code | Analysis |
|---------|------|----------|
| 26-39 | `CONFIG` object | Global configuration constants |
| 27-28 | `GRID_ROWS/COLS: 9` | 9x9 hexagonal grid (81 cells total) |
| 29 | `HEX_SIZE: 40` | Base size for hexagon calculations |
| 30-38 | `COLORS` array | 7 ball colors: red, green, blue, yellow, cyan, magenta, orange |
| 41 | `HEX_WIDTH` calculation | Width = sqrt(3) × size ≈ 69.28px |
| 42 | `HEX_HEIGHT` calculation | Height = 2 × size = 80px |
| 43 | `HEX_HORIZ_SPACING` | Horizontal spacing equals hexagon width |
| 44 | `HEX_VERT_SPACING` | Vertical spacing = 0.75 × height = 60px (accounts for offset rows) |

---

## HexaLines Class - Constructor & Create (Lines 46-73)

### Constructor (Lines 47-49)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 47-49 | `constructor()` | Initializes Phaser Scene with name 'HexaLines' |

### Create Method (Lines 51-73)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 52 | `this.board` | 2D array (9×9) initialized with null values representing empty cells |
| 53 | `this.score` | Game score, starts at 0 |
| 54 | `this.nextColors` | Array to store next 3 ball colors for preview |
| 55 | `this.selectedBall` | Tracks currently selected ball (null or ball object) |
| 56 | `this.isAnimating` | Flag to prevent input during animations |
| 58-59 | Board dimensions | Calculates pixel width/height of the entire board |
| 60-61 | `offsetX/Y` | Centers board horizontally, positions 300px from top |
| 63-66 | Setup methods | Generates textures, creates UI, draws grid |
| 68 | Input listener | Registers pointerdown handler |
| 70-72 | Initial spawn | Generates colors, spawns 5 balls, generates new colors |

---

## Texture & UI Generation (Lines 75-104)

### generateTextures (Lines 75-85)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 76 | Create graphics object | Temporary graphics for texture generation |
| 78-79 | White filled circle | Main ball body, full opacity, radius = HEX_SIZE/2 (20px) |
| 80-81 | Highlight circle | Small white circle (radius 3) offset at (-4,-4) for 3D effect |
| 82 | Generate texture | Creates 'ball' texture at 80×80 pixels (2× HEX_SIZE) |

### createUI (Lines 87-104)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 88 | Title text | "HEXA LINES" centered at y=80, 48px bold white |
| 90 | Score display | Shows "Score: 0" at y=140, yellow 32px text |
| 92 | "Next:" label | Labels the preview area at y=200 |
| 94-98 | Next preview | Creates 3 ball sprites centered horizontally with 60px spacing |
| 100-103 | Restart button | Styled text button at bottom, calls `scene.restart()` on click |

---

## Coordinate Conversion (Lines 106-129)

### hexToPixel (Lines 106-110)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 107 | X calculation | Adds horizontal offset + column offset + row offset (odd rows shifted right by half spacing) + half hexagon width |
| 108 | Y calculation | Adds vertical offset + row × vertical spacing + hexagon height |

### pixelToHex (Lines 112-129)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 113-114 | Remove offsets | Calculates position relative to board origin |
| 116-117 | Initial estimation | Rounds to nearest grid position |
| 119-120 | Calculate errors | Distance from estimated cell center |
| 122-126 | Column adjustment | Adjusts column based on error threshold (0.4 × HEX_SIZE) to handle hexagon stagger |
| 128 | Clamp to bounds | Ensures row/col stay within grid limits |

---

## Hexagon Drawing (Lines 131-178)

### drawHexGrid (Lines 131-141)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 132-133 | Create graphics | New graphics object with dark gray fill |
| 135-140 | Nested loops | Iterates all 81 cells, calls drawHexagon for each |

### drawHexOutlines (Lines 143-153)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 144-145 | New graphics + line style | 2px stroke, gray color (#444444) |

### drawHexagon (Lines 155-178)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 156-164 | Calculate 6 vertices | Uses angles -30°, 30°, 90°, 150°, 210°, 270° (flat-top hexagon) |
| 166-168 | Fill operation | If `fill=true`, fills hexagon with current fillStyle |
| 169-177 | Stroke operation | If `stroke=true`, draws hexagon outline using beginPath/moveTo/lineTo/closePath/strokePath |

---

## Game Logic Methods (Lines 180-233)

### getEmptyCells (Lines 180-188)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 181 | Initialize array | Empty cells array |
| 182-186 | Scan board | Iterates grid, adds empty cell coordinates to array |

### generateNextColors (Lines 190-198)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 191 | Clear array | Resets nextColors |
| 192-197 | Fill & display | Picks 3 random colors from CONFIG.COLORS, updates preview sprites |

### spawnBalls (Lines 200-233)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 201-202 | Get empty cells | Returns early if no empty cells (calls gameOver) |
| 204 | Limit count | Won't spawn more balls than empty cells |
| 206-208 | Random selection | Picks random empty cell, removes from available list |
| 210 | Color assignment | Uses random color if spawning 5 initial balls, otherwise uses `nextColors[i]` |
| 214 | Create sprite | Ball spawns at scale 0 (for animation), tinted with color |
| 216 | Update board | Stores ball data in board array |
| 218-223 | Spawn animation | Scale tween from 0→1 over 300ms with Back.out easing |
| 226-232 | Empty board check | After 400ms delay, checks if board is still full (game over) |

---

## Input Handling (Lines 235-268)

### handleInput (Lines 235-268)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 236 | Animation guard | Returns early if `isAnimating=true` |
| 238 | Convert coordinates | Pixel → hex grid coordinates |
| 240 | Bounds check | Ignores clicks outside grid |
| 244-259 | Ball selection | If clicking occupied cell: clears previous selection tint, sets new selection with pulsing scale animation |
| 260-267 | Ball movement | If clicking empty cell with selection: finds path, moves ball, or shakes camera if no path exists |

---

## Hex Grid Neighbors (Lines 270-291)

### getHexNeighbors (Lines 270-291)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 271 | Row parity check | Odd rows have different neighbor offsets in hex grid |
| 272-280 | Odd row neighbors | 6 neighbors: N, NE, E, W, S, SE |
| 281-290 | Even row neighbors | 6 neighbors: NW, N, E, W, SW, S |

> **Note:** Odd rows are shifted right, so neighbors adjust accordingly.

---

## Pathfinding (Lines 293-321)

### findPath (Lines 293-321)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 294 | Same cell check | Returns empty path if start = target |
| 296-298 | BFS setup | Queue with start position, visited array marks start as visited |
| 300-319 | BFS loop | Standard breadth-first search |
| 303-305 | Target found | Returns path when reaching target |
| 307-318 | Neighbor exploration | Adds unvisited, empty cells to queue with extended path |
| 320 | No path | Returns null if queue exhausted |

> **Algorithm:** Breadth-First Search (BFS) guarantees shortest path in unweighted grid.

---

## Ball Movement (Lines 323-356)

### moveBall (Lines 323-356)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 324 | Set animating | `isAnimating = true` prevents input |
| 325-326 | Remove from source | Stores ball data, clears source cell |
| 328-329 | Reset animation | Kills scale tween, resets scale to 1 |
| 331 | Clear selection | `selectedBall = null` |
| 333-336 | Build tween list | Creates array of position targets for chained movement |
| 338-355 | Execute movement | Chains tweens to animate ball along path |
| 342 | Update board | Places ball in target cell |
| 344 | Check lines | Checks for 5+ balls in a line |
| 345-348 | Spawn new balls | If no lines cleared: spawns 3 new balls, checks again, generates next colors |
| 350-352 | Unlock input | Sets `isAnimating = false` if board not full |

---

## Line Checking (Lines 358-410) - CRITICAL SECTION

### checkLines (Lines 358-410)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 359 | `ballsToRemove` Set | Stores unique positions of balls to remove |
| 361-362 | Grid iteration | Scans all 81 cells |
| 363 | Skip empty | Continues if cell is empty |
| 364 | Get ball color | Stores color of current ball |
| 366-379 | Direction pairs | Defines 3 line directions based on row parity |
| 367-372 | **Even row dirs** | Horizontal (±0,±1), Vertical (±1,0), Diagonal (±1,∓1) |
| 373-378 | **Odd row dirs** | Horizontal (±0,±1), Vertical (±1,±1), Diagonal (±1,0) |
| 381-401 | Line extension | For each direction pair, extends line in both directions |
| 384-396 | Extend loop | Follows direction until hitting non-matching color or boundary |
| 398-400 | Line detected | If 5+ balls in line, adds all positions to remove set |
| 405-409 | Execute removal | If any balls to remove, calls `removeBalls()`, returns true |

### Line Detection Algorithm
```
For each ball:
  For each of 3 directions:
    Extend line in both directions
    If total >= 5 balls:
      Mark all for removal
```

---

## Ball Removal (Lines 412-441)

### removeBalls (Lines 412-441)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 413 | `isAnimating = true` | Prevents input during removal |
| 414 | Ball count | Stores number of balls being removed |
| 416-418 | Score calculation | Base 10 points + 5 per ball beyond 5 |
| 420-434 | Animate removal | Each ball scales to 0, fades out, then destroyed |
| 436-440 | Unlock after delay | 300ms delay matches animation duration, then sets `isAnimating = false` |

---

## Game Over (Lines 443-462)

### gameOver (Lines 443-462)
| Line(s) | Code | Analysis |
|---------|------|----------|
| 444 | Lock input | `isAnimating = true` |
| 445 | Dark overlay | Semi-transparent black rectangle |
| 446-447 | Game over text | Large red "GAME OVER", white score display |
| 449-457 | Restart prompt | Pulsing cyan "Tap to Restart" text |
| 459-461 | Restart handler | One-time click listener to restart scene |

---

## Game Initialization (Lines 465-477)

| Line(s) | Code | Analysis |
|---------|------|----------|
| 465-475 | Phaser config | Configures game: AUTO renderer, FIT scaling, 720×1280, dark background |
| 477 | Create game | Instantiates Phaser.Game with config, starts the game |

---

## Key Observations

### Potential Issues

1. **Line 344-348: Redundant checkLines() call**
   - `checkLines()` called before spawnBalls(3), then called again
   - If balls spawned don't complete a line, second call is redundant

2. **Line 350-352: Premature isAnimating reset**
   - `isAnimating = false` set immediately if no new lines cleared
   - Spawned balls still animating (300ms scale animation)

3. **Lines 226-232: spawnBalls animation timing**
   - 400ms delay to check full board
   - But spawned balls have 300ms animation + spawn loop is synchronous

4. **Line 436-440: removeBalls timing**
   - 300ms delay to set `isAnimating = false`
   - Individual ball animations complete, but state management may conflict with new input

### Line Detection Direction Vectors

| Row Type | Direction | Vectors |
|----------|-----------|---------|
| Even (0,2,4,6,8) | Horizontal | (0, ±1) |
| Even | Vertical | (±1, 0) |
| Even | Diagonal | (±1, ∓1) |
| Odd (1,3,5,7) | Horizontal | (0, ±1) |
| Odd | Vertical | (±1, ±1) |
| Odd | Diagonal | (±1, 0) |

### Score Calculation
```
Score = 10 + (ballsRemoved - 5) × 5
Examples:
  5 balls = 10 points
  6 balls = 15 points
  7 balls = 20 points
  ...
  10 balls = 35 points
```
