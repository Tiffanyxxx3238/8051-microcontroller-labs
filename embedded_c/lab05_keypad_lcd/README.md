# Lab 05 — 4×4 Keypad + 16×2 LCD Display (Embedded C)

Interfaces a 4×4 matrix keypad and a 16×2 character LCD (HD44780 controller) using C51. Keypresses are scanned, decoded, and displayed on the LCD in real time.

## Files

| File | Description |
|------|-------------|
| `keypad_lcd_display.c` | Full keypad scan + LCD display driver |
| `Delay.h` | Shared delay utilities (Delay1ms, Delay5ms, Delay40us) |

## Concepts

- **`sbit` hardware mapping** — `sbit RS = P1^0` binds a C identifier directly to a specific MCU pin  
- **Column-drive / row-read keypad scan** — drives one column low at a time, reads which row goes low; `keymap[4][4]` lookup decodes the (col, row) pair to a character  
- **HD44780 LCD protocol** — `LCD_Command()` sends control bytes (RS=0), `LCD_Data()` sends characters (RS=1); both require a 40 μs EN pulse  
- **LCD initialization sequence** — function set, display on, entry mode set commands must be sent in the correct order with timing delays  
- **Debounce** — `Keypad_WaitRelease()` + `Delay5ms()` prevents repeated character registration on a single press

## Pinout

| Signal | Pin | Direction |
|--------|-----|-----------|
| LCD data bus | P0 | OUT |
| RS, RW, EN | P1.0–P1.2 | OUT |
| Keypad columns KC0–KC3 | P2.0–P2.3 | OUT |
| Keypad rows KR0–KR3 | P2.4–P2.7 | IN |

## Key Functions

```c
unsigned char Keypad_Scan(void);   // returns ASCII char of pressed key
void LCD_Command(unsigned char);   // sends command byte to LCD
void LCD_Data(unsigned char);      // sends data byte (character) to LCD
```
