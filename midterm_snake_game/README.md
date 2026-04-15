# Midterm Project — Snake Game on 8×8 LED Matrix (8051 Assembly)

A fully playable Snake game written in pure 8051 Assembly, running on a dual 8×8 LED matrix driven by P0 and P1. All game logic — snake movement, collision detection, speed scaling, and game-over handling — is implemented without any library or OS support.

## Files

| File | Description |
|------|-------------|
| `snake_game_8x8led.asm` | Complete snake game (~500 lines of Assembly) |
| `Delay.inc` | Included delay subroutine |

## Features

- Directional control via P3 buttons (up/down/left/right)  
- Snake grows on food collection  
- Speed increases as snake length grows (tick threshold decreases)  
- Collision detection: wall boundaries and self-collision  
- Game-over: full LED blink pattern  
- Reset: P3.1 restarts the game from initial state

## Concepts

- **Snake body as RAM linked list** — head and body segments stored as (row, col) pairs in internal RAM starting at `50H`/`70H`; shift-copy on each move  
- **LED matrix multiplexing** — P0 drives the row pattern for the left half, P1 for the right half; `DISPLAY_ALL` subroutine scans both in sequence fast enough to appear simultaneous  
- **Timer0 for non-blocking timing** — tick counter in `4AH:4BH` (16-bit) increments every `DELAY_5MS` call; snake moves only when tick exceeds `49H:48H` (speed threshold), then counter resets  
- **Speed scaling** — food collection decrements the tick threshold, shortening the time between moves  
- **Game state flag** — `47H` = 0 means game active; nonzero triggers `GAME_OVER_BLINK` branch in main loop  
- **Collision detection** — after computing new head position, scans all body segments; match → game over

## Memory Layout

```
40H–46H  game state variables (direction, speed, food position)
47H      game-over flag
48H:49H  speed threshold (16-bit)
4AH:4BH  tick counter (16-bit)
50H–6FH  snake body X coordinates (max 16 segments)
70H–8FH  snake body Y coordinates (max 16 segments)
```

## Hardware

- LED matrix left half: P0 (rows)  
- LED matrix right half: P1 (rows)  
- Direction buttons: P3.2–P3.5  
- Reset button: P3.1
