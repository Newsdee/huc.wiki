# Stdio —`printf`,`sprintf`,`puts`
HuCC implements a compact subset of`<stdio.h>`tuned for the PC-Engine. The output goes to the BAT (background tile map) using the font installed via`set_font_color`/`set_font_pal`; there is no console abstraction.

ioInclude`<stdio.h>`to use these functions.

## Formatted Output

#### `printf()`
int __fastcall printf( unsigned char *format, ... );Writes to the BAT cursor at`(vdc_tty_x, vdc_tty_y)`. Up to four`unsigned int`varargs are supported. The cursor advances per character; line wrap returns to`vdc_tty_x_lhs`.

#### `sprintf()`
int __fastcall sprintf( unsigned char *string, unsigned char *format, ... );Formats into a caller-provided buffer. No bounds checking — make sure the buffer is large enough.

#### `puts()`/`putchar()`
void __fastcall __macro puts( unsigned char *string );void __fastcall __macro putchar( unsigned char ascii );Output a NUL-terminated string or a single character. The same control codes and escape sequences as`printf`are honoured.

### Conversion Specifiers
| Specifier | Meaning |
| --- | --- |
| %d/%i | Signed decimal (16-bit). |
| %u | Unsigned decimal (16-bit). |
| %x/%X | Lower- / upper-case hexadecimal. |
| %c | Character. |
| %s | NUL-terminated string. |
| %% | Literal%. |

Width / pad-zero flags work as in C99 (e.g.`%04x`). The`+`and space flags are honoured for`%d`only;`%u`treats`+`as space (HuCC deviation from GCC). Floats and`long`are**not supported**.

## Virtual-Terminal Control Codes
Embedded in any`printf`/`puts`string:

| Code | Effect |
| --- | --- |
| \n | Carriage-return + line-feed: cursor X ←vdc_tty_x_lhs, cursor Y advances by 1. |
| \r | Carriage-return only: cursor X ←vdc_tty_x_lhs. |
| \f | Form-feed: clears the BAT, then homes cursor to(vdc_tty_x_lhs, vdc_tty_y_top). |

## Escape Sequences
Each escape begins with`\e`(or`\x1B`), followed by an ASCII*decimal*number, then a single-letter command:

```
"\e10X"  // move cursor to BAT column 10
"\e3Y"   // move cursor to BAT row 3
"\e2P"   // switch printf to palette 2
```
| Letter | Range | Meaning |
| --- | --- | --- |
| X | 0..127 | Set current X coordinate (column). |
| Y | 0..63 | Set current Y coordinate (row). |
| L | 0..127 | Set minimum X (left margin used by\n/\r). |
| T | 0..63 | Set minimum Y (top margin used by\f). |
| P | 0..15 | Set the BAT palette used for subsequent characters. |

> **[WARNING] Decimal, not hex**
>
> The number after`\e`is parsed in**decimal**, not hexadecimal.`"\e1FX"`sets X to 1 and then prints`FX`as text.

## Cursor State Variables
You can also set the cursor and margins by writing the globals directly (declared in`<stdio.h>`):

- `vdc_tty_x`,`vdc_tty_y`— current cursor.
- `vdc_tty_x_lhs`,`vdc_tty_y_top`— left/top margins used by`\r`,`\n`,`\f`.
- `sgx_tty_*`— twin variables for VDC2 (SuperGrafx).

## Worked Example

```
#include <huc.h>
#include <stdio.h>

int main(void) {
    set_font_pal(0);
    set_color_rgb(1, 7, 7, 7);  // white text
    load_default_font();
    cls();

    printf("\e2X\e1YHello, PCE!\n");
    printf("score = %05d\n", 1234);
    printf("vram  = $%04X\n", 0x1000);

    for (;;) vsync();
    return 0;
}
```
[snippets/printf_demo.c](snippets/printf_demo.c)— minimal compilable variant of the listing above.
---

## See Also
- [Function Index](hucc-reference.md)
- [Font Setup](ref-graphics.md#fonts)— required before`printf`.
- [New? Start Here](getting-started.md)