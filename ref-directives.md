# Preprocessor Directives & Macros
Reference for assembler-level directives and built-in macros for data embedding and system constants.

## Preprocessor Directives
HuCC supports several assembler-level directives for embedding data and code:

#### `#incbin(symbol, "file")`
Include raw binary file as ROM data. Zero BSS cost. Access via`farmemcpy()`or direct indexing.

```
#incbin(my_data, "assets/data.bin");
// Access: farmemcpy(buf, my_data, 128);
// Or: val = my_data[index];
```

#### `#incspr(symbol, "file", cols, rows, ...)`
Include sprite graphics from indexed PNG. Generates CHR data and palette.

```
#incspr(player, "player.png", 2, 8);
#incpal(player_pal, "player.png");
```

#### `#incchr(symbol, "file")`
Include background CHR tiles from indexed PNG.

#### `#incpal(symbol, "file")`
Include palette data from image file. Data is`unsigned int[]`(word array). Access as`pal[N]`,**not**`pal[N*2] | (pal[N*2+1]<<8)`.

#### `#inctile(symbol, "file")`
Include tile data for 16x16 tile maps. Use with`#inctilepal`.

#### `#inctilepal(symbol, "file")`
Include per-tile palette group assignment (1 byte per tile).**Completely different format from`#incpal`**— never pass`#incpal`data to`sgx_set_tile_data()`.

#### `#defspr()`
Define sprite pattern data inline. Multi-line commands may break assembly output when verbose comments interfere with line continuation.

#### `#defpal()`
Define palette data inline. May cause bank overflow errors in some cases.

#### `#asm`/`#asmdef`
Embed raw assembly code or definitions.

```
#asm
    lda #$01
    sta VDC_SR
#endasm
```

## Macros & Constants

### Bank and Size Macros
#define BANK(datasym)   ((unsigned) (&__bank__ ## datasym))#define SIZEOF(datasym) ((unsigned) (&__sizeof__ ## datasym))#define COUNTOF(datasym) ((unsigned) (&__countof__ ## datasym))
### Screen Size Constants
| Constant | Resolution |
| --- | --- |
| SCR_SIZE_32x32 | 256×224 (standard) |
| SCR_SIZE_64x32 | 512×224 (wide) |
| SCR_SIZE_32x64 | 256×448 (tall) |
| SCR_SIZE_64x64 | 512×448 (large) |

### Sprite Size Constants
| Constant | Size | VRAM Words |
| --- | --- | --- |
| SZ_16x16 | 16×16 | 64 (0x40) |
| SZ_16x32 | 16×32 | 128 (0x80) |
| SZ_32x32 | 32×32 | 256 (0x100) |
| SZ_32x64 | 32×64 | 512 (0x200) |

### Scroll Split Flags
| Constant | Value | Description |
| --- | --- | --- |
| BKG_ON | 0x80 | Enable background in split region |
| BKG_OFF | 0x00 | Disable background |
| SPR_ON | 0x40 | Enable sprites in split region |
| SPR_OFF | 0x00 | Disable sprites |

### Hardware Registers
Hardware registers are defined in`include/hucc/pcengine.inc`. Key addresses:

| Register | Address | Description |
| --- | --- | --- |
| VDC_SR | $0200 | VDC Status Register |
| VCE_CTA | $0402 | VCE Color Table Address |
| VCE_CTW | $0404 | VCE Color Table Write |
| PSG_R0 | $0800 | PSG Channel Select |
| PSG_R1 | $0801 | PSG Main Amplitude |
| IO_PORT | $1000 | I/O Port (joypad, multitap) |

---

## See Also
- [Function Index](hucc-reference.md)— Overview of all HuCC functions