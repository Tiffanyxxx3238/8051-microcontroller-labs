# Lab 01 — Dot Product (8051 Assembly)

Computes the dot product of two integer vectors stored in 8051 internal RAM using the hardware `MUL AB` instruction. Three progressively more advanced versions are included.

## Files

| File | Description |
|------|-------------|
| `dot_product.asm` | Baseline: fixed 8-element vectors, result in R3 |
| `dot_product_variable_n.asm` | Extended: vector length n read from RAM address `30H` at runtime |
| `dot_product_overflow_detect.asm` | Extended: detects and counts MUL overflows; outputs overflow level to P0/P1 |

## Concepts

- **Register indirect addressing** — `MOV A, @R0` / `MOV @R1, A` to read/write RAM arrays  
- **`MUL AB`** — 8×8 unsigned multiply; result in A (low byte) and B (high byte)  
- **`DJNZ Rn, label`** — decrement-and-jump loop without a separate compare instruction  
- **Overflow handling** — checking B register after MUL to detect products > 255; R4 counts overflow occurrences and drives LED output

## Progression

```
dot_product.asm
  └─ hardcoded n=8, result in R3

dot_product_variable_n.asm
  └─ n read from 30H → loop length configurable without recompiling

dot_product_overflow_detect.asm
  └─ adds overflow counter (R4)
  └─ maps overflow count to P0/P1 LED pattern for visual indication
```

## Hardware

- Vectors stored at `20H–27H` (array A) and `28H–2FH` (array B)
- Result accumulated in R3
- Overflow indicator: P0 / P1 port LEDs
