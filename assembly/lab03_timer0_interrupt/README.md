# Lab 03 — Timer0 Interrupt-Driven LED Rotation (8051 Assembly)

Rotates a single lit LED on P0 using a Timer0 ISR instead of busy-wait delays. The main loop is empty — all timing logic lives in the interrupt handler.

## Files

| File | Description |
|------|-------------|
| `timer0_led_rotate.asm` | Baseline: magic-number timer reload, 4-tick counter before each LED step |
| `timer0_led_rotate_named_constants.asm` | Refactored: all constants defined with `EQU` (TH0_INIT, TL0_INIT, CNT_TARGET); longer period |

## Concepts

- **Timer0 Mode 1 (16-bit)** — `MOV TMOD, #01H`; counts from reload to `FFFFh` then fires overflow interrupt  
- **Interrupt vector** — ISR placed at `000BH` (Timer0 overflow vector); `LJMP` dispatches to handler  
- **Reload on every ISR entry** — TH0/TL0 must be reloaded manually in Mode 1 to maintain period  
- **Multi-tick counting** — ISR decrements `CNT`; LED advances only when CNT reaches 0 and is reset, multiplying the visible period without a longer timer  
- **`RL A` pattern shift** — stored in RAM variable `PATTERN`/`WALK`, rotated each LED update  
- **Named constants with `EQU`** — second version replaces raw hex with readable labels, improving maintainability

## Timer Math (baseline, 12 MHz)

```
Reload = 0xB200  →  (0xFFFF - 0xB200 + 1) × (12/12MHz) ≈ 20 ms per overflow
CNT_TARGET = 4   →  4 × 20 ms = 80 ms per LED step
```

## Hardware

- LED output: P0 (active low)  
- No button input — rotation starts immediately on power-on
