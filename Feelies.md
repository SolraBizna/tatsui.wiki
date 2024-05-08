All of the feelies are optional. Their presence or absence is entirely at the whim of the game. Other than simple "power" and "error" LEDs, these are the territory of the minicomputer fetishist.

# Blinkenlights

Indicator lights. May present in one of four configurations:

- A single light, controlled by bit 0. Ideally green.
- Two lights, controlled by bits 0 and 1, respectively green and red (power and error).
- A full array of 32 minicomputer-esque [blinkenlights](https://upload.wikimedia.org/wikipedia/commons/f/fa/DEC_PDP-8%2C_Stuttgart%2C_cropped.jpg).
- The full array of 32 blinkenlights *and* the pair of green/red lights; if any of bits 2-31 are set, the blinkenlights are used, and if none of bits 2-31 are set, 0 and 1 control the green/red lights instead.

If blinkenlights are present, they may be shown in one row, two rows, or four rows. If we designate the blinkenlights 0 (least significant bit) through 9 then A through V (most significant bit):

```
One row:
VUTS RQPO  NMLK JIHG  FEDC BA98  7654 3210

Two rows:
VUTS RQPO  NMLK JIHG
FEDC BA98  7654 3210

Four rows:
VUTS RQPO
NMLK JIHG
FEDC BA98
7654 3210
```

The different spacings between groups of four lights are only a suggestion. They may be spaced horizontally however you like.

**Support:** No lights, or one of the four configurations given above. If you provide a full set of 32 blinkenlights, 32 switches that go with them, and the four [IPL](IPL) buttons, you should note in the [Environment ROM](Environment_ROM) that IPL can be supported.

**Location:** CSR 0x9C0 `sblinkenlights`

**Use by BIOS:** BIOS will blink bit 0 during boot, and set it once initial boot is complete. BIOS will set bit 1 if there is an unrecoverable problem. If IPL is performed, BIOS will show the most recently entered program word on the blinkenlights.

# Switches

Toggle switches with a very obvious visual indicator for their current state.

You can have up to 32 of these. You can arrange them however you want, but if you have the full set of blinkenlights, you *should* do one of two things:

- A switch below each corresponding blinkenlight. Switch flipped up, toward the blinkenlight, means on (1), switch flipped down means off (0).
- If two or four rows of blinkenlights, switches in the same arrangement as the blinkenlights.

**Support:** Anywhere between 0 and 32, with *either* no correlation at all with the blinkenlights *or* the exact above recommendation. If you provide a full set of 32 blinkenlights, 32 switches that go with them, and the four IPL buttons, you should note in the [Environment ROM](Environment_ROM) that [IPL](IPL) can be supported.

**Location:** CSR 0xDE0 `sswitches` reports the state of each switch.

**Use by BIOS:** If IPL is performed, the switches are used to input each program word.

# Buttons

You may provide any number of soft buttons. You can give the buttons any 32-bit identifier, except that 0, 0xFFFFFFFE, and 0xFFFFFFFF are used for other purposes.

Bear in mind that if [IPL](IPL) is supported, button IDs 1 through 4 are meaningful for the IPL process.

**Support:** Any number of buttons. If you provide a full set of 32 blinkenlights, 32 switches that go with them, and the four IPL buttons, you should note in the [Environment ROM](Environment_ROM) that IPL can be supported.

**Location:** CSR 0xDE1 `sbuttonpress` reports the most recent button press, 0 if no button was pressed since last read, 0xFFFFFFFE if there was more than one button press, or 0xFFFFFFFF if there are no buttons to press. If enabled, interrupt 16 is fired whenever a button is pressed.

**Use by BIOS:** If IPL is performed, buttons 1 through 4 will control the IPL process.

*Note:* You may offer "hard buttons" that do things like reset the machine or turn it on and off. If you do, they're outside the scope of this specification. Unfortunately, Tatsui's "soft buttons" don't allow simultaneous presses to register, nor do they let you detect how long a button is held for.

# Seven-segment display

Four digits of seven-segment display, suitable for displaying numbers, limited Latin, and certain symbols.

Each byte of the register is one of the digits. The rightmost digit is the least significant byte, and the leftmost digit is the most significant byte. Within a digit, the segments correspond to the following bit numbers:

```
 0
5 1
 6
4 2
 3
```

For example, if you set bits 0, 1, 2, 3, and 6 (0x4F) you will create the appearance of a numeral 3:

```
 -
  |
 -
  |
 -
```

The eighth bit draws a dot somewhere on the display. The locations of the dots, and the bytes they come from:

```
 -     -     -     -  
| |   | |   | |   | | 
 -     -  0  -     -  
| |   | |   | |   | | 
 -  3  -  2  -  1  -  
```

**Support:** All or nothing. Either all four digits and all four dots are present, or the display is entirely absent.

**Location:** CSR 0x9C1 `ssevensegment`

**Use by BIOS:** If the respective bit is set in the [Environment ROM](Environment_ROM), the BIOS will set the seven segment display with various diagnostic codes during boot, and clear it once boot is complete. If there is a problem during boot, the diagnostic code that is left on display will tell you what step failed.
