# 8051 Microcontroller Labs

**Course:** Microcomputer Principles (微算機原理與應用實驗課)  
**Institution:** Chang Gung University — Dept. of Computer Science & Information Management  
**Tools:** Keil μVision · 8051 Assembly (A51) · Embedded C (C51)  
**Hardware:** AT89C51/AT89S51 · GPIO P0–P3 · Timer0 · External interrupts

---

## Repository Structure

```
8051-microcontroller-labs/
│
├── assembly/                        # Labs 1–4: bare-metal 8051 Assembly
│   ├── lab01_dot_product/
│   ├── lab02_led_shift/
│   ├── lab03_timer0_interrupt/
│   └── lab04_button_direction/
│
├── embedded_c/                      # Labs 5–6: Embedded C (C51)
│   ├── lab05_keypad_lcd/
│   ├── lab05_bonus_lcd_calculator/
│   ├── lab06_buzzer_music/
│   └── lab06_bonus_interrupt_music/
│
├── midterm_snake_game/              # Midterm project: Snake on 8×8 LED matrix
├── final_multimode_music_player/    # Final project: Multi-song player + custom LCD
│
├── README.md
└── .gitignore
```

The `assembly/` group covers register-level programming with no OS or library support.  
The `embedded_c/` group introduces peripheral abstraction (LCD driver, keypad scanner, tone generator) written in C51.  
Both midterm and final projects integrate multiple peripherals into complete standalone applications.

---

## Lab Summaries

| Folder | Language | Topic |
|--------|----------|-------|
| `lab01_dot_product` | ASM | Vector dot product; register indirect addressing, MUL, DJNZ |
| `lab02_led_shift` | ASM | Key-triggered LED shift; RL/RR, software delay, port polling |
| `lab03_timer0_interrupt` | ASM | Timer0 ISR-driven LED rotation; interrupt vector, reload math |
| `lab04_button_direction` | ASM | Button-controlled bidirectional LED; debounce, CPL, context save |
| `lab05_keypad_lcd` | C | 4×4 keypad scan + 16×2 LCD (HD44780); sbit, timing-critical EN pulse |
| `lab05_bonus_lcd_calculator` | C | Dual-line LCD calculator; cursor, buffer management, special keys |
| `lab06_buzzer_music` | C | Music playback via buzzer; Timer0 as tone generator, note/duration arrays |
| `lab06_bonus_interrupt_music` | C | Same melody, Timer0 ISR-driven (non-blocking state machine) |
| `midterm_snake_game` | ASM | Full Snake game on 8×8 LED matrix; state machine, collision, speed scaling |
| `final_multimode_music_player` | C | 3-mode player: 3 songs + custom LCD CGRAM characters, mode switching |

---

## Skills Demonstrated

- 8051 Assembly: register banks, bit-addressable memory, ISR design, PUSH/POP context save  
- Embedded C (C51): `sbit`/`sfr` hardware mapping, `code` segment for ROM constants, `bit` type  
- Peripheral drivers: LCD HD44780, 4×4 matrix keypad, buzzer tone generation  
- Timer/Interrupt: Timer0 Mode 1, reload value calculation, multi-level tick counting  
- System design: state machines, debounce logic, double-buffering, real-time game loop  

---

## Development Environment

- **Assembler / Compiler:** Keil μVision (A51 + C51)  
- **MCU:** AT89C51, 12 MHz crystal  
- **Build outputs committed:** source files only (`.asm`, `.c`, `.h`, `.inc`)  
  Build artifacts (`.HEX`, `.OBJ`, `.LST`, `.ABS`, `.M51`) are excluded via `.gitignore`
