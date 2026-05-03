# Overview
This guide introduces the HuCC PC-Engine toolchain for C programmers. If you know C but are new to the PC-Engine (TurboGrafx-16) platform, this page covers the essentials: hardware basics, the HuCC compiler, build process, and memory model.

## Your First Program
Here is the minimal HuCC program that displays text on screen:

```
// hello.c — Minimal HuCC program
#include <huc.h>

void main(void)
{
    set_color_rgb(1, 7, 7, 7);    // Set palette 1 to white
    set_font_color(1, 0);          // Foreground=1, background=0
    set_font_pal(0);                // Use palette 0 for font
    load_default_font();            // Load CHR font into VRAM
    put_string("Hello, PCE!", 8, 13);  // Print at tile (8,13)
}
```
Compile and run:

```
# Compile to assembly
hucc -O2 hello.c

# Assemble and link to .pce ROM
pceas -S -l 3 -o hello.pce --raw --hucc hello.s

# Run in tgemu emulator
tgemu hello.pce
```

> **[NOTE] Note**
>
> The`huc.h`header includes all HuCC library declarations. It automatically includes platform-specific headers for graphics, sound, and input. For CD-ROM projects,`huc.h`is the standard entry point.

## Build System

### Two-Step Compilation
HuCC uses a two-step build process, similar to traditional C toolchains:

1. **Compile:**`hucc`translates`.c`source to`.s`assembly
2. **Assemble:**`pceas`assembles`.s`to`.pce`ROM image

You can combine both steps by omitting`-s`:

```
# Single command: compile + assemble
hucc -O2 mygame.c

# Output: mygame.s â†’ mygame.pce (automatic)
```

### Compiler Flags
| Flag | Description |
| --- | --- |
| -O2 | Optimization level 2 (default) |
| -O0 | No optimization |
| -msmall | Small memory model (reduced code size) |
| -fno-recursive | Disable recursion (saves stack space) |
| -sgx | Enable SuperGrafx (dual VDC) support |
| --cd | Output CD-ROM format |
| -gC | Generate debug symbols for source-level debugging |
| -v | Verbose output (includes source in assembly comments) |
| -DNAME=VALUE | Define preprocessor symbol |

### Makefile Integration
The repository includes a top-level`Makefile`that builds everything:

```
# Build the entire toolchain
make

# Build examples
make examples

# Run compiler tests
make test

# Verify example SHA1 checksums
make check
```

## Memory Model
The PC-Engine memory map is divided into several regions. Understanding this layout is critical for correct program behavior.

### Address Space Overview
| Range | Size | Description |
| --- | --- | --- |
| $0000–$1FFF | 8 KB | MPR0 — system / hardware I/O page |
| $2000–$3FFF | 8 KB | MPR1 — WRAM (mapped from physical bank$F8). C globals, BSS, heap, and the C ZP stack live here. |
| $2000–$20FF | 256 B | HuCC "zero-page" region (low end of WRAM): C globals at$2000–$2007, ZP stack at$2008–$2067, stack pointer__spat$206D, system / runtime vars above. |
| $4000–$5FFF | 8 KB | MPR2 — typically CD-ROM RAM (CD builds) or unused (HuCard). |
| $6000–$DFFF | 32 KB | MPR3–MPR6 — bank-switchable ROM (HuCC code, const data,#incbinassets).farmemcpy()uses MPR3/4 for far ROM access. |
| $E000–$FFFF | 8 KB | MPR7 — startup / interrupt-vector bank (always mapped to bank 0 of the cartridge). |

> **[NOTE] Note: Bank-Shorthand Notation**
>
> Older HuC docs use "`$F8000`" or "`$F800`" as shorthand for "physical bank`$F8`, offset 0" — those are not real CPU addresses. The HuC6280 has a 21-bit physical address space split into 256 banks of 8 KB; user code only ever sees the eight 8 KB logical pages above (`$0000–$FFFF`). WRAM is physical bank`$F8`, normally mapped through MPR1 to logical`$2000–$3FFF`.

### Zero-Page Layout
The HuCC "zero-page" actually lives at the low end of WRAM (logical`$2000–$20FF`via MPR1, physical bank`$F8`). It is shared between the compiler runtime, the C ZP stack, and system vars:

| Range | Content |
| --- | --- |
| $2000–$2007 | HuCC reserved scratch (BP, low temps) |
| $2008–$2067 | C ZP stack (96 bytes whenHUCC_STACK_SZ=96; max practical 128 with HuTrack). Grows downward from the high end. |
| $206D | Stack pointer__sp(starts atHUCC_STACK_SZ, decrements on push). |
| $2078–$20DB | HuTrack engine ZP variables (when sound is enabled). |
| $20EC–$20FF | System variables (SI, DI, AX, BX, CX, DX, IRQ, joypad). |

> **[WARNING] Warning: Stack Overflow**
>
> The C ZP stack is only 96–128 bytes.`__sp`wraps silently past`$00`to`$FF`, stomping compiler scratch and (with HuTrack) sound engine variables — with no trap. All locals cost 2 bytes each (even`char`). Use`-fno-recursive`to move locals to BSS, or promote frequently-used locals to file-scope globals.

### WRAM and BSS
All uninitialized C variables (including`const`arrays) are placed in WRAM bank F8 (BSS section). This is a common source of confusion:

```
// WRONG: This consumes 256 bytes of WRAM!
const unsigned char lookup_table[256] = { ... };

// RIGHT: Zero-cost ROM data via #incbin
#incbin(lookup_table, "lookup.bin");
// Access via farmemcpy() or direct indexing
```

### VRAM Layout
The HuC6270 VDC has**64 KB of VRAM**(32K 16-bit words at addresses`$0000–$7FFF`in VDC space). VRAM is accessed indirectly through the VDC — it is not memory-mapped into the CPU's address space. A typical user-driven layout (the defaults that the HuCC runtime assumes):

| VRAM Address | Content |
| --- | --- |
| $0000–$0FFF | BAT (Background Attribute Table) —32×32 = 1024words at defaultSCR_SIZE_32x32. Larger BAT sizes consume more. |
| $1000–$1FFF | Background CHR tiles (256 tiles × 16 words = 4K words). Customizable viaset_tile_data()/load_tile(). |
| $2000–$5FFF | Sprite pattern data (variable). Each 16×16 sprite =$40words; up to 32×64 =$200words. |
| $6000–$7EFF | Free space — typically used for fonts, procedural CHR, GFX-mode framebuffer. |
| $7F00–$7FFF | SATB (Sprite Attribute Table) — 64 entries × 4 words = 256 words. Pushed from RAM bysatb_update(); default location used by the HuCC runtime. |

> **[WARNING] Critical: VRAM Overlap**
>
> Overlapping VRAM ranges cause visual corruption. Always verify tile counts before placing sprite data. When using`#incchr _OPTIMIZE`, compute the actual CHR end as`unique_tile_count × 0x10`words, not the image dimensions.

## HuCC Language Differences from Standard C

### Supported Features
- ANSI-style function declarations with prototypes
- Structs and unions (no passing/returning by value)
- Anonymous structures and`typedef`
- Signed and unsigned scalars (`char`is**unsigned**by default)
- Initialization of scalars, arrays, and compound types (globals and static locals)
- Function-like macros and`#if`/`#elif`
- `malloc()`/`free()`heap allocator
- C++-style`//`comments
- `goto`and labels

### Known Limitations
- No floating-point support
- No passing/returning structs by value (pointers only)
- No type casting to struct pointers
- No initialization of variable pointers or automatic local arrays
- No anonymous structs
- `#ifdef`inside function bodies is**not supported**— use runtime`if (sgx_detected)`checks instead
- `char`is**unsigned**— never use`-1`as a sentinel

> **[NOTE] Tip: Textual Includes**
>
> HuCC supports`#include "module.c"`to share scope (statics/globals) across files. Separate`.c`files on the command line are separate translation units with no symbol sharing. Use textual includes when modules need access to the including file's globals.

## Next Steps
- Read the[Graphics Reference](ref-graphics.md)for complete API documentation
- Study the[Example Projects](examples.md)for compilable code patterns
- Check the[Utility Tools](tools.md)for asset conversion workflows
- See[hardware overview](index.md#hardware-overview)for PC-Engine specifications