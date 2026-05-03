# Graphics Functions
Reference for graphics and video functions, including palette management, VRAM access, sprites, and scrolling.

### Color and Palette

#### `set_color()`
void __fastcall set_color( unsigned int index, unsigned int value );Set a palette color. Index 0–255 (0–15 for BG, 256–271 for sprite palettes).

**Parameters:**

- `index`— Color table address (VCE_CTA). BG: 0–255, Sprite: 256–271
- `value`— 9-bit color value:`(g<<6)|(r<<3)|b`where r/g/b are 0–7

#### `set_color_rgb()`
void __fastcall set_color_rgb( unsigned int index, unsigned char r, unsigned char g, unsigned char b );Convenience wrapper for`set_color()`. r/g/b are 0–7 (3-bit).

#### `get_color()`
unsigned int __fastcall __macro get_color( unsigned int index );Read a palette color.**Note:**Cannot read back sprite palettes (VCE palette RAM is write-only after`set_sprpal()`). Read from original`#incpal`arrays instead.

#### `load_palette()`
void __fastcall load_palette( unsigned char palette, unsigned char __far *data, unsigned char num_palettes );Load palette data from ROM.`palette`is the starting palette index (0 for BG, 16+ for sprites).

#### `read_palette()`
void __fastcall read_palette( unsigned char palette, unsigned char num_palettes, unsigned int *destination );Snapshot current hardware palette to WRAM. Useful for fade transitions.

### Screen and Display

#### `init_256x224()`
void __fastcall init_256x224( void );Initialize standard 256×224 pixel display mode.

#### `init_240x208()`
void __fastcall init_240x208( void );Initialize 240×208 pixel display mode (sharper pixels, smaller area).

#### `cls()`
void __fastcall cls( void );void __fastcall cls( unsigned int tile );Clear screen. Fills BAT with opaque font space characters. Use`cls(0)`for transparent background.

#### `disp_on() / disp_off()`
void __fastcall disp_on( void );void __fastcall disp_off( void );Enable/disable display. Use around screen setup to prevent garbage frames.

#### `vsync()`
void __fastcall vsync( void );void __fastcall vsync( unsigned char count );Wait for vertical blank.`vsync(n)`waits n frames. Essential for game loop timing (60 Hz NTSC).

### VRAM Access

#### `load_vram()`
void __fastcall __macro load_vram( unsigned int vram, unsigned char __far *data, unsigned int num_words );Copy data to VRAM.`vram`is VRAM address,`data`is WRAM source,`num_words`is word count.

#### `far_load_vram()`
void __fastcall __macro far_load_vram( unsigned int vram, unsigned int num_words );Copy from ROM (far pointer) to VRAM. Uses MPR bank switching.

#### `get_vram() / put_vram()`
unsigned int __fastcall __macro get_vram( unsigned int address );void __fastcall __macro put_vram( unsigned int address, unsigned int data );Read/write single VRAM word at address.

#### `vram_addr()`
unsigned int __fastcall __macro vram_addr( unsigned char bat_x, unsigned char bat_y );Compute VRAM address from BAT tile coordinates.

### Sprites

#### `spr_set()`
void __fastcall spr_set( unsigned char index );Select sprite slot (0–63). All subsequent`spr_*`calls affect this sprite.

#### `spr_x() / spr_y()`
void __fastcall spr_x( unsigned int x );void __fastcall spr_y( unsigned int y );Set sprite position. X: 0–511, Y: 0–255.

#### `spr_pattern()`
void __fastcall spr_pattern( unsigned int pattern );Set sprite pattern (CHR tile) address in VRAM.

#### `spr_ctrl()`
void __fastcall spr_ctrl( unsigned char ctrl, unsigned char size );Set sprite control flags and size. Flags:`FLIP_X`,`FLIP_Y`,`PRIO`. Size:`SZ_16x16`,`SZ_16x32`,`SZ_32x32`, etc.

#### `spr_pal()`
void __fastcall spr_pal( unsigned char palette );Set sprite palette (0–15). Each palette has 16 colors.

#### `spr_pri()`
void __fastcall spr_pri( unsigned char priority );Set sprite priority (0 = behind BG, 1 = in front).

#### `satb_update()`
void __fastcall satb_update( void );Push sprite attribute table to VRAM.**Must be called every frame**for sprite animation — changes only write to a RAM buffer until pushed.

### Scrolling

#### `scroll_split()`
void __fastcall scroll_split( unsigned char index, unsigned char screen_line, unsigned int bat_x, unsigned int bat_y, unsigned char display_flags );Define a scroll split region.`index`is split number,`screen_line`is scanline,`bat_x/bat_y`are scroll offsets,`display_flags`is`BKG_ON | SPR_ON`.

#### `disable_split() / disable_all_splits()`
void __fastcall disable_split( unsigned char index );void __fastcall __macro disable_all_splits( void );Disable individual or all scroll splits.

> **[NOTE] Scrolling Example: Pinned HUD**
>
> To create a pinned HUD (e.g., top status bar) while the rest of the screen scrolls, define two split regions:

```
// Region 0: Pinned HUD (Lines 0-4)
scroll_split(0, 0, 0, 0, BKG_ON | SPR_ON);

// Region 1: Scrolling Gameplay (Lines 5-27)
// Use a variable for bat_x/bat_y to create movement
scroll_split(1, 5, player_x - 128, player_y - 64, BKG_ON | SPR_ON);
```
**Crucial:**For pinned regions, set`bat_y`equal to the scanline offset if you want it to stay fixed relative to the screen. If all splits use`bat_y = 0`, they will all show BAT row 0.

## Tilemaps (CHR & BLK Maps)
HuCC ships two tilemap libraries on top of the base graphics primitives:

- **chrmap**(`hucc-chrmap.h`) — flat 8×8 character maps in BAT format. Up to 256×32 tiles, 16 KB max.
- **blkmap**(`hucc-blkmap.h`) — 16×16 meta-tile (block) maps with optional collision flags and multi-screen layouts. Up to 128×128 blocks; multi-screen up to 1024 screens.

Both libraries draw into a window of the BAT and follow a "set source → configure window → draw / scroll" workflow. Map data is referenced by far pointer, so it can live in any ROM bank.

> **[NOTE] Far-pointer requirement**
>
> Map data must be passed as`unsigned char __far *`. Use`#incbin(symbol, "file.bin")`to embed map data in ROM and pass`symbol`directly — HuCC promotes it to a far pointer automatically. Never copy maps through`const`arrays;`const`data lands in BSS, not ROM.

### CHR Maps (8×8 BAT)

#### `set_chrmap()`
void __fastcall __nop set_chrmap( unsigned char __far *chrmap, unsigned char tiles_w );Tell the chrmap engine where the source BAT data lives and how wide it is (in 8×8 tiles). Stores the bank/address into`vdc_map_bank`/`vdc_map_addr`.

#### `draw_bat() / scroll_bat() / blit_bat()`
void __fastcall draw_bat( void );void __fastcall scroll_bat( void );void __fastcall blit_bat( unsigned char tile_x, unsigned char tile_y, unsigned char tile_w, unsigned char tile_h );`draw_bat()`redraws the entire window from`vdc_map_pxl_x`/`vdc_map_pxl_y`.`scroll_bat()`updates only the newly-revealed edge after the pixel coordinates change.`blit_bat()`stamps a sub-rectangle.

### Block Maps (16×16 meta-tiles)

#### `set_blocks()`
void __fastcall set_blocks( unsigned char __far *blk_def, unsigned char __far *flg_def, unsigned char number_of_blocks );Register the block definitions (each block is 4 BAT entries describing the four 8×8 quadrants) and an optional flag/mask table.**Required before`draw_map()`**. Pass`NULL`for`flg_def`if collision flags are not used.

#### `set_blkmap() / set_multimap()`
void __fastcall __macro set_blkmap( unsigned char __far *blk_map, unsigned char blocks_w );void __fastcall __macro set_multimap( unsigned char __far *multi_map, unsigned char screens_w );Point the engine at a single-screen block map or a multi-screen map directory.`blocks_w`/`screens_w`is the map width in blocks/screens.

#### `draw_map() / scroll_map() / blit_map()`
void __fastcall draw_map( void );void __fastcall scroll_map( void );void __fastcall blit_map( unsigned char tile_x, unsigned char tile_y, unsigned char tile_w, unsigned char tile_h );Same draw/scroll/blit pair as chrmap, but expands each block into a 2×2 BAT cluster. The view origin is`vdc_map_pxl_x`/`vdc_map_pxl_y`; the visible window size is`vdc_map_draw_w`/`vdc_map_draw_h`in characters.

#### `get_map_block()`
unsigned char __fastcall get_map_block( unsigned int x, unsigned int y );Returns the block index at pixel coordinate`(x, y)`. Side effects: writes the block's flag byte to`map_blk_flag`and the mask/overlay byte to`map_blk_mask`. Use these for collision and per-block sprite hints.

### SGX Variants
Each chrmap/blkmap entry point has an`sgx_`-prefixed twin (`sgx_set_chrmap`,`sgx_draw_map`,`sgx_get_map_block`, etc.) that targets VDC2 on a SuperGrafx system. They share the same signatures but use the`sgx_*`globals (`sgx_map_pxl_x`,`sgx_map_bank`, …). Only call them after`sgx_detect()`returns non-zero.

[snippets/chrmap_demo.c](snippets/chrmap_demo.c)— minimal "load map → draw → scroll" loop.  
[examples/hucc/scroll/](examples.md#scrolling)— full project showing chrmap + scroll splits.
---

## See Also
- [Function Index](hucc-reference.md)— Overview of all HuCC functions
- [Scrolling Demo](examples.md#scrolling)— Full compilable example project