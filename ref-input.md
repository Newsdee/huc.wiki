# Input Functions
Reference for reading user input from joypads and mice.

### Joypad

#### `joy()`
unsigned int __fastcall __macro joy( unsigned char which );Read current joypad state. Returns bit mask of pressed buttons.`which`is port number (0–4).

#### `joytrg()`
unsigned int __fastcall __macro joytrg( unsigned char which );Read joypad trigger (buttons pressed this frame only). Auto-cleared after read.

### Button Constants
| Constant | Value | Description |
| --- | --- | --- |
| JOY_A/JOY_I | 0x01 | Button A (I) |
| JOY_B/JOY_II | 0x02 | Button B (II) |
| JOY_SLCT/JOY_SEL | 0x04 | Select |
| JOY_STRT/JOY_RUN | 0x08 | Start (Run) |
| JOY_UP | 0x10 | D-pad Up |
| JOY_RGHT/JOY_RIGHT | 0x20 | D-pad D-pad Right |
| JOY_DOWN | 0x40 | D-pad Down |
| JOY_LEFT | 0x80 | D-pad Left |
| JOY_C/JOY_III | 0x0100 | Button C (III) — 6-button pad |
| JOY_D/JOY_IV | 0x0200 | Button D (IV) |
| JOY_E/JOY_V | 0x0400 | Button E (V) |
| JOY_F/JOY_VI | 0x0800 | Button F (VI) |

### Mouse
Mouse support is enabled via`SUPPORT_MOUSE`define in`joypad.asm`. Mouse delta values are available in`mouse_x[]`and`mouse_y[]`arrays.

---

## See Also
- [Function Index](hucc-reference.md)— Overview of all HuCC functions