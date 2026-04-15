# Lab 05 Bonus — Dual-Line LCD Calculator (Embedded C)

Extends the keypad + LCD lab into a calculator-style input interface. Two 20-character screen buffers are maintained in RAM and redrawn on every keypress. Supports cursor movement across both LCD rows, backspace, and clear.

## Files

| File | Description |
|------|-------------|
| `lcd_calculator_keypad.c` | Full dual-line LCD calculator with keypad input |
| `Delay.h` | Shared delay utilities |

## Concepts

- **Double-buffering** — `line1[20]` and `line2[20]` arrays hold the full screen state; `LCD_Redraw()` writes both lines to LCD on every update, avoiding partial-update flicker  
- **Cursor management** — `cursor_pos` tracks absolute position (0–39 across both lines); logic maps it to LCD DDRAM addresses (`0x80` for line 1, `0xC0` for line 2)  
- **Special key handling:**
  - `*` — clears both buffers and resets cursor  
  - `#` — evaluates / confirms input (newline equivalent)  
  - `A` — backspace (decrements cursor, clears character)  
- **Keypad scan reused** — same column-drive / row-read approach from Lab 05, same `keymap[4][4]`

## Differences from Lab 05

| Feature | Lab 05 | Lab 05 Bonus |
|---------|--------|--------------|
| Screen lines used | 1 | 2 |
| Screen state | none (direct write) | buffered in `line1[]` / `line2[]` |
| Cursor tracking | none | `cursor_pos` (0–39) |
| Special keys | none | `*` clear, `#` confirm, `A` backspace |
| Redraw strategy | per character | full redraw on every keypress |

## Hardware

Same pinout as Lab 05 (P0 = LCD data, P1.0–1.2 = RS/RW/EN, P2 = keypad).
