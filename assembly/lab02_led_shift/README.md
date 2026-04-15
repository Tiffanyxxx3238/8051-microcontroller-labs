# Lab 02 — LED Shift (8051 Assembly)

Key-triggered LED shift patterns on Port P0. Three versions explore different timing and movement behaviors.

## Files

| File | Description |
|------|-------------|
| `led_shift_single.asm` | Single lit LED rotates left continuously after keypress |
| `led_shift_slower_delay.asm` | Same logic, software delay doubled (slower visible speed) |
| `led_shift_bounce_effect.asm` | 5-LED group scans right then left in a bounce/knight-rider pattern |

## Concepts

- **Port polling** — `MOV A, P1` + `JZ WAIT_KEY` to spin until any key is pressed  
- **`RL A` / `RR A`** — rotate accumulator left/right for LED shift without a branch  
- **Software delay subroutine** — nested DJNZ loops (R0→R1→R2) calibrated for ~100 ms at 12 MHz  
- **Multi-LED masking** — `MOV A, #11111000B` to light 5 LEDs simultaneously, then RR to scroll them

## Progression

```
led_shift_single.asm
  └─ 1 lit LED, RL A, fast delay (R0=10)

led_shift_slower_delay.asm
  └─ same pattern, delay loop R0=20 → half speed

led_shift_bounce_effect.asm
  └─ 5-LED group, scans right (RR A, 5 steps) then left (RL A, 5 steps), loops
```

## Hardware

- Key input: P1 (any high bit = pressed)  
- LED output: P0 (active low — `0` = LED on)
