# HuCC PC-Engine Toolchain Documentation
Welcome to the documentation for the HuCC PC-Engine C development toolkit. This toolchain provides a C compiler (HuCC), assembler (pceas), and supporting utilities for developing games and applications for the NEC PC-Engine (TurboGrafx-16) console.

## Quick Links

### For Newcomers
- [**New? Start Here**](Getting-Started)- Friendly entry point: workflow at a glance, the five gotchas every new HuCC programmer trips on, and a recommended reading order
- [Overview](Overview) - Introduction to the PC-Engine hardware and HuCC compiler
- [Your First Program](Overview#your-first-program)- A minimal "Hello World" example
- [Build System](Overview#build-system)- How to compile and link your projects

### API Reference
- [Function Index](hucc-reference)- Overview of all HuCC functions
- [Graphics Functions](ref-graphics)- VRAM, sprites, palettes, scrolling
- [Sound Functions](ref-sound)- PSG, ADPCM, HuTrack integration
- [Input Functions](ref-input)- Joypad, mouse, multitap support
- [Memory Functions](ref-memory)- Strings, ROM access, random numbers
- [Directives & Macros](ref-directives)- #incbin, #inctile, #incpal, etc.

### Example Projects
- [Example Projects](examples)- Compilable sample code
- [Obeybrew Tutorials](examples#tutorials)- Step-by-step learning path
- [Shoot 'em up Demo](examples#shmup)- Full game with sprites and collision
- [Scrolling Demo](examples#scrolling)- Split-screen scrolling techniques

### Utility Tools
- [Utility Tools](tools)- Asset conversion and compression utilities
- [pce2png](tools#pce2png)- Convert emulator memory dumps to images
- [wav2vox](tools#wav2vox)- Convert WAV to ADPCM VOX format
- [mod2mml](tools#mod2mml)- Convert MOD tracker files to MML

---

## Toolchain Components
| Tool | Location | Purpose |
| --- | --- | --- |
| hucc | src/hucc/ | C compiler for HuCard ROM (.pce, .sgx) and CD-ROM (.iso) |
| pceas | src/mkit/as/ | PC-Engine 6502-compatible assembler |
| isolink | src/isolink/ | CD-ROM linker |
| tgemu | tgemu/ | Built-in emulator for test verification |
| huc | src/huc/ | an older compiler, which inspired the creation HuCC (deprecated but kept for backwards compatibility) |

## Hardware Overview
The PC-Engine (TurboGrafx-16) is a 16-bit console released by NEC in 1987. Key specifications:

- **CPU:** HuC6280 — 8/16-bit 6502-compatible at 7.16 MHz (max) / 1.79 MHz (slow mode), with built-in 6-channel PSG. NTSC and PAL variants exist.
- **VRAM:** 64 KB (32K 16-bit words) inside the HuC6270 VDC; not memory-mapped, accessed via VDC registers. Stores BAT, CHR tiles, sprite patterns, and the SATB.
- **WRAM:** 8 KB physical (bank`$F8`), normally mapped via MPR1 to logical`$2000–$3FFF`. Holds BSS, heap, and the C ZP stack at`$2008–$2067`.
- **Video:** HuC6270 VDC + HuC6260 VCE — 256x224 (or 240x208) pixels, 32 palettes of 16 colors (16 BG + 16 sprite), 64 hardware sprites.
- **Audio:** 6-channel PSG inside the HuC6280 (channels 5–6 also act as DDA/PCM); CD-ROM System Card adds 1 ADPCM channel.
- **Cartridge:** Up to 8 MB ROM with bank switching (MPR0–MPR7 registers, 8 KB banks).

> **[NOTE] Note**
>
> This documentation focuses on **HuCC**, the latest and most advanced C compiler for the PC Engine, TurboGrafx-16, SuperGrafx, and Duo models. The legacy `huc` compiler shares much of the same syntax but has a different library only kept for compatibility (porting your project to HuCC is highly encouraged).