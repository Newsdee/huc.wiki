# Example Projects
The`examples/`directory contains compilable sample projects demonstrating various HuCC features. Each example has its own`Makefile`and build scripts.

## Obeybrew Tutorials (HuCC)
A step-by-step learning path based on the classic Obeybrew PC-Engine tutorials. Each tutorial builds on the previous one.

| Example | Concepts Demonstrated |
| --- | --- |
| Tutorial 1 | Basic setup, palette, font, text output |
| Tutorial 2 | Variables, arithmetic,put_number() |
| Tutorial 3 | Sprite loading,load_vram(),spr_set() |
| Tutorial 4 | Sprite animation,satb_update() |
| Tutorial 5 | Joypad input,joy(),joytrg() |
| Tutorial 6 | Background tiles,load_background() |
| Tutorial 7 | Complete game loop, collision detection |

### Example: Tutorial 1

```
// examples/hucc/obeybrew-tutorial1/tutorial1.c
#include <huc.h>

void main(void)
{
    set_color_rgb(1, 7, 7, 7);
    set_font_color(1, 0);
    set_font_pal(0);
    load_default_font();
    put_string("Hello, PCE World!", 8, 13);
}
```

## Shoot 'em up Demo (HuC)
A complete shoot 'em up game demonstrating sprite management, collision detection, and game loops.

### Key Features
- Player sprite with directional movement
- Bullet system with active/inactive states
- Enemy spawning and movement
- Collision detection (bullet vs enemy, player vs enemy
- Score tracking and high score
- Explosion animation

### Code Structure

```
// examples/huc/shmup/shmup.c
#include <huc.h>

// Asset inclusion
#incspr(bonk, "charwalk.pcx",0,0,2,8)
#incpal(bonkpal, "charwalk.pcx")
#incspr(bullet, "bullet.pcx",0,0,1,1)
#incchr(scene_chr, "scene.png")
#incpal(scene_pal, "scene.png")
#incbat(scene_bat, "scene.png",0x1000,32,28)

// Game objects
struct bullet {
    int x, y;
    char active;
};
struct bullet bullets[MAX_BULLETS];

struct ship {
    int x, y;
    char active;
    char vx, vy;
};
struct ship ships[MAX_SHIPS];

void main(void)
{
    // Initialize sprites
    init_satb();
    spr_set(0);
    spr_x(bonkx);
    spr_y(bonky);
    spr_pattern(0x5000);
    spr_ctrl(FLIP_MAS|SIZE_MAS, FLIP_X|SZ_32x32);

    // Load assets
    load_palette(16, bonkpal, 1);
    load_vram(0x5000, bonk, 0x400);

    // Game loop
    while(!dead) {
        vsync();
        int j1 = joy(0);

        // Handle input
        if (j1 & JOY_LEFT)  bonkx -= SPEED_X;
        if (j1 & JOY_RIGHT) bonkx += SPEED_X;

        // Update sprites
        satb_update();
    }
}
```

### Build

```
cd examples/huc/shmup
make
```

## Scrolling Demo (HuCC)
Demonstrates split-screen scrolling with`scroll_split()`. Shows how to create HUD regions that stay pinned while the background scrolls.

### Key Concepts
- Multiple scroll split regions
- Pinned HUD at top, scrolling gameplay below
- `scroll_split(index, screen_line, bat_x, bat_y, flags)`
- Setting`y`equal to`top`for pinned regions

> **[WARNING] Common Mistake**
>
> For split-screen layouts where text rows must stay pinned while background scrolls, set`y`equal to`top`for each split. If`y=0`for all splits, every region shows BAT row 0 instead of the row matching that screen position.

## SuperGrafx Examples
Examples demonstrating SuperGrafx (SGX) dual-VDC features. Compile with`-sgx`flag.

### SGX-Specific Features
- Dual VDC (VDC1 + VDC2) for parallax or overlay effects
- `sgx_set_screen_size()`,`sgx_set_tile_data()`
- `sgx_scroll_split()`for split-screen on VDC2
- `sgx_detect()`for hardware detection

### SGX Tile Loading
VDC2 has only the 4-param version of`sgx_set_tile_data()`:

```
// SGX tile loading — use #inctile + #inctilepal (NOT #inctile_ex)
#inctile(sgx_tiles, "stars.pcx")
#inctilepal(sgx_paltable, "stars.pcx")

// ...
sgx_set_tile_data(sgx_tiles, 40, sgx_paltable, 16);
```

> **[WARNING] Critical: #incpal vs #inctilepal**
>
> `#incpal`= raw 9-bit RGB color values (32 bytes per palette).`#inctilepal`= per-tile palette GROUP assignment (1 byte per tile).**NEVER pass`#incpal`data to`sgx_set_tile_data()`**as the palette table — it corrupts VRAM addresses.

### SGX Initialization

```
// Call sgx_detect() at global startup, not deferred to a sub-mode
unsigned char sgx_detected;

void main(void)
{
    sgx_detected = sgx_detect();  // Always run, regardless of game mode

    if (sgx_detected) {
        sgx_set_screen_size(SCR_SIZE_32x32);
        sgx_set_map_data(levelmap, SCR_W, 16);
        sgx_set_tile_data(sgx_tiles, num_tiles, sgx_paltable, 16);
        sgx_load_tile(BACKGROUND_OFFSET);
        sgx_load_map(0, 0, 0, 0, SCR_W, 16);
    }
}
```

## Running Examples

### Build All Examples

```
# From repository root
make examples

# Or build individual example
cd examples/huc/shmup
make
```

### Run in Emulator

```
# Run a compiled .pce or .iso
tgemu examples/huc/shmup/shmup.pce

# Run with debug symbols
tgemu -g examples/huc/shmup/shmup.pce
```

### Verify Checksums

```
# Verify all example outputs match known-good SHA1 values
make check
```

---

## See Also
- [Overview](overview.md)— Platform introduction and memory model
- [Function Index](hucc-reference.md)— Complete API documentation
- [Utility Tools](tools.md)— Asset conversion utilities
- [Index](index.md)— Documentation navigation