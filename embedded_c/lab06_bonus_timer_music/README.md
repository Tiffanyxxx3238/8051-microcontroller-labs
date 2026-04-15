# Lab 06 Bonus — Interrupt-Driven Music Playback (Embedded C)

Replays the same Ode to Joy melody as Lab 06, but replaces the blocking `Play()` loop with a Timer0 ISR state machine. The CPU is free between note transitions — a significant architectural improvement over the busy-wait version.

## Files

| File | Description |
|------|-------------|
| `buzzer_music_interrupt_driven.c` | Non-blocking Timer0 ISR music player |
| `Delay.h` | Shared delay utilities |

## Concepts

- **Non-blocking ISR architecture** — the Timer0 ISR handles each half-period toggle autonomously; `main()` never blocks waiting for a note to finish  
- **State machine in ISR** — four global state variables track playback position:
  - `idx` — current note index in `Song[]`
  - `tick` — toggle count within the current note (counts up to 200)
  - `shortRest` — flag: insert short silence between notes
  - `longRest` — flag: insert long silence at end of song
- **Automatic song looping** — when `idx` reaches the end of `Song[]`, it resets to 0 and a long rest is inserted before replay

## Architectural Difference vs Lab 06

| Aspect | Lab 06 (blocking) | Lab 06 Bonus (ISR-driven) |
|--------|-------------------|--------------------------|
| CPU during note | 100% busy in `Play()` loop | free; ISR handles toggling |
| Between-note delay | `Delay_ms()` blocking call | ISR counts rest ticks |
| Expandability | cannot respond to input during playback | main loop free for button/LCD |
| Code structure | sequential procedural | state machine |

## State Machine (ISR logic)

```
Timer0 overflow fires every half-period of current note:
  if shortRest → count down rest ticks, then advance idx
  if longRest  → count down long rest, then reset idx to 0
  else         → toggle BZ, increment tick
                 if tick == 200 → note done, set shortRest, load next note reload
```

## Hardware

- Buzzer: P0.0  
- Timer0: Mode 1 (16-bit), reloaded in ISR each overflow
