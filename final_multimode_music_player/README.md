# Final Project — Multi-Mode Music Player with Custom LCD Graphics (Embedded C)

A three-mode embedded application combining music playback, custom LCD character rendering, and real-time mode switching via a push-button. Each mode plays a different song while displaying a matching custom bitmap on the LCD.

## Files

| File | Description |
|------|-------------|
| `multimode_music_player.c` | Complete multi-mode player (~200 lines) |
| `Delay.h` | Shared delay utilities |

## Modes

| Mode | Song | LCD Custom Character |
|------|------|----------------------|
| `MODE_XMAS` (0) | We Wish You a Merry Christmas | Christmas tree |
| `MODE_NEWYR` (1) | Ode to Joy | Smiley face |
| `MODE_STAR` (2) | Twinkle Twinkle Little Star | Star |

Press button S1 (P1.4) at any time to cycle to the next mode.

## Concepts

- **Custom LCD CGRAM characters** — each icon is defined as an 8-byte bitmap array in `code` segment and uploaded to the LCD's Character Generator RAM at startup via `LCD_Command(0x40 + addr)` + 8 `LCD_Data()` calls  
- **Mode state machine** — `currentMode` variable (0/1/2) drives both song selection and LCD icon selection; S1 press cycles and reinitializes display  
- **Parallel song/duration arrays** — each song is stored as `unsigned int code Song[]` (Timer0 reload values) and `unsigned char code Dur[]` (beat counts); indexed together for playback  
- **Timer0 tone generator** — same toggle-based approach as Lab 06; `Play()` produces a note by toggling BZ (P1.3) at the note's half-period frequency  
- **`0` as rest** — reload value `0x0000` in `Song[]` is treated as a silent rest (skips tone generation, only delay)  
- **Full peripheral integration** — buzzer, LCD (text + custom char), and keypad-style button all active simultaneously

## Custom Character Encoding Example

```c
// Christmas tree — 5×8 pixel bitmap
uchar code christmasTree[8] = {
    0x18,   // ..XX....
    0x3C,   // .XXXX...
    0x7E,   // XXXXXX..
    0x18,   // ..XX....
    0x3C,   // .XXXX...
    0x7E,   // XXXXXX..
    0xFF,   // XXXXXXXX  (trunk base)
    0x18    // ..XX....  (trunk)
};
```

## Hardware

| Signal | Pin |
|--------|-----|
| LCD data bus | P0 |
| LCD RS, RW, EN | P1.0–P1.2 |
| Buzzer (BZ) | P1.3 |
| Mode button (S1) | P1.4 |
