# NanoPixel Arcade

A small handheld game console I built around an Arduino Nano and a 0.96" OLED screen. It has two buttons and a buzzer, and runs a simple runner game: jump over cacti, duck under flying obstacles. I designed the PCB myself in EasyEDA.

<img width="1680" height="1050" alt="NanoPixel Arcade PCB" src="https://github.com/user-attachments/assets/59a867bb-cdea-40ce-b1fa-18be04f1086a" />
<img width="1680" height="1050" alt="NanoPixel Arcade build" src="https://github.com/user-attachments/assets/175fc6e6-6440-420b-8902-7f9a991bc988" />

## About

I wanted to make a small game console with as few parts as possible. The buttons use the Nano's internal pull-up resistors, so there are no external resistors on the board. The OLED connects over I2C and the buzzer gives sound for jumping, scoring and game over.

- 128x64 monochrome OLED (SSD1306)
- Two buttons: Jump (D2) and Duck (D3)
- Passive buzzer on D8
- Runs from USB or a 5V power bank, with a slide switch for power

## Parts

| Part | Designator | Qty | Price (USD) |
| :--- | :--- | :---: | :---: |
| Arduino Nano V3.0 (ATmega328P) | U1 | 1 | 2.80 |
| 0.96" I2C OLED (SSD1306) | DISP1 | 1 | 1.85 |
| 6x6mm tact switch | SW1, SW2 | 2 | 0.08 |
| Passive buzzer, 5V, 12mm | BZ1 | 1 | 0.25 |
| 1x4 female header (OLED) | J1 | 1 | 0.05 |
| 1x15 female header (Nano) | J2, J3 | 2 | 0.15 |
| Mini slide switch | SW_PWR | 1 | 0.10 |

## Wiring

| Part | Pin | Nano |
| :--- | :--- | :--- |
| OLED | GND | GND |
| OLED | VCC | 5V |
| OLED | SCL | A5 |
| OLED | SDA | A4 |
| Jump button | one side | D2 (other side to GND) |
| Duck button | one side | D3 (other side to GND) |
| Buzzer | + | D8 (- to GND) |

Both buttons use `INPUT_PULLUP`, so pressed = LOW.

## How to play

1. Switch it on.
2. Press Jump or Duck to start.
3. Jump over cacti and hold Duck to go under the flying obstacles.
4. You get 1 point per obstacle, and the game speeds up as your score goes up.
5. When you crash, you hear a tone and see your score. Press Jump to restart.

## Software

You need two libraries from the Arduino Library Manager: **Adafruit SSD1306** and **Adafruit GFX**.

1. Clone the repo: `git clone https://github.com/<your-username>/NanoPixel-Arcade.git`
2. Open `src/NanoPixel_Arcade.ino` in the Arduino IDE.
3. Pick **Arduino Nano** as the board and **ATmega328P** as the processor. If the upload fails, try **ATmega328P (Old Bootloader)**, since many clone boards need it.
4. Choose your port and upload.

## Files

```
docs/       photos and schematic
hardware/   BOM and Gerbers
src/        Arduino code
```

## License

MIT, see [LICENSE](LICENSE).
