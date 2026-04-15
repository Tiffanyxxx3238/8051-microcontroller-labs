# Lab 06 — Buzzer Music Playback (Embedded C)

Plays a melody (Ode to Joy) through a piezo buzzer using Timer0 as a software tone generator. Each note is produced by toggling the buzzer pin at the note's frequency.

## Files

| File | Description |
|------|-------------|
| `buzzer_ode_to_joy.c` | Blocking tone generator; plays full melody in a loop |
| `Delay.h` | Shared delay utilities |

## Concepts

- **Timer0 as tone generator** — each note is encoded as a 16-bit Timer0 Mode 1 reload value; the timer overflows at the note's half-period, at which point the buzzer pin is toggled  
- **Frequency encoding** — reload = `0xFFFF - (Fosc / (2 × f × 12)) + 1`; stored as named `#define` constants (DO, RE, MI …)  
- **Parallel duration array** — `Song[]` and `Dur[]` are parallel `code`-segment arrays; index `i` gives the note and its beat count simultaneously  
- **`busy-wait` tone loop** — `Play()` runs 200 toggle cycles per note call; `Delay_ms()` between notes creates the silent gap for rhythm  
- **`code` segment** — ROM arrays declared with `unsigned int code Song[]` so they live in flash, not the 128-byte RAM

## Note Encoding Example

```c
#define DO 0xF22A   // C4  ≈ 262 Hz
#define RE 0xF3C2   // D4  ≈ 294 Hz
#define MI 0xF536   // E4  ≈ 330 Hz

void Play(unsigned int reload) {
    for (i = 0; i < 200; i++) {
        TH0 = reload >> 8;  TL0 = reload & 0xFF;
        TR0 = 1;
        while (!TF0);       // wait for overflow
        TR0 = 0;
        BZ = ~BZ;           // toggle buzzer
    }
}
```

## Hardware

- Buzzer: P0.0 (toggle-driven, no amplifier needed for piezo)
