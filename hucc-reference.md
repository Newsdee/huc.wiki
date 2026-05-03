# HuCC Function Index
Complete reference for HuCC library functions, organized by subsystem. All functions are declared in headers under`include/hucc/`and implemented in corresponding`.asm`files.

> **[NOTE] Note**
>
> Functions marked`__fastcall`use register passing (AX, BX, etc.) for speed. Functions marked`__macro`are inline assembly macros expanded at compile time.

### Graphics
Palette, VRAM, Sprites, and Scrolling.

[View Reference](ref-graphics.md)
### Sound
PSG, ADPCM, and HuTrack music engine.

[View Reference](ref-sound.md)
### Input
Joypad and Mouse handling.

[View Reference](ref-input.md)
### Memory
Strings, ROM access, and Random numbers.

[View Reference](ref-memory.md)
### Directives & Macros
Binary embedding and system constants.

[View Reference](ref-directives.md)
---

## Quick Links
- [Overview](overview.md)— Platform introduction and memory model
- [Example Projects](examples.md)— Compilable sample code
- [Utility Tools](tools.md)— Asset conversion utilities
- [Index](index.md)— Documentation navigation