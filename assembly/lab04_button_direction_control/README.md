# Lab 04 — Button-Controlled Bidirectional LED Shift (8051 Assembly)

A push-button on P1.0 toggles the LED shift direction (left ↔ right) in real time. Direction state is stored in a bit-addressable flag; the Timer0 ISR reads it every tick and calls the appropriate shift subroutine.

## Files

| File | Description |
|------|-------------|
| `button_led_direction.asm` | Baseline: magic-number constants, bit flag `20H.0`, ISR with PUSH/POP |
| `button_led_direction_refactored.asm` | Refactored: all constants named with `EQU` (TH0_INIT, CNT_TARGET, DIR_FLAG), SP initialized |

## Concepts

- **Hardware debounce** — 20 ms software delay after button edge detected; second read confirms press before toggling  
- **Bit-addressable RAM** — `DIR_FLAG EQU 20H.0`; `CPL DIR_FLAG` flips direction without touching other bits  
- **ISR context save/restore** — `PUSH ACC` / `PUSH PSW` at ISR entry, `POP PSW` / `POP ACC` before `RETI` to preserve main-loop state  
- **Wait-for-release** — `JNB P1.0, WAIT_RELEASE` after toggle prevents repeated firing while button is held  
- **Wrap-around detection** — `JB ACC.7, SR_WRAP` in `SHIFT_RIGHT` catches the LED reaching the MSB end and wraps it  
- **Named constants (`EQU`)** — refactored version gives every magic number a readable label

## State Machine

```
Main loop:
  wait for P1.0 low  →  delay 20ms  →  confirm still low
  →  CPL DIR_FLAG  →  wait for release  →  repeat

Timer0 ISR (every ~1ms, triggers LED step every 40 ticks):
  read DIR_FLAG
    0  →  SHIFT_RIGHT  (RR A, wrap if needed)
    1  →  SHIFT_LEFT   (RL A, wrap if needed)
```

## Hardware

- Button: P1.0 (active low, internal pull-up)  
- LED output: P0 (active low)
