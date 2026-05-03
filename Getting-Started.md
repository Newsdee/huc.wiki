# New? Start Here
If you already write C, you are halfway there. You don't need to master 6502 assembly to ship something on the PC-Engine (TurboGrafx-16). HuCC bridges the gap: you write C, it generates assembly, and `pceas` turns that into a ROM the hardware can run.

This page is the friendly entry point. The [Overview](overview) goes deeper into hardware specifics, memory model, and the build system once you're ready.

## What is HuCC?
HuCC is a specialized C compiler for the PC-Engine. It is*not*GCC, Clang, or MSVC — it is a small single-pass compiler tuned for the extreme constraints of a 1987 console: an 8 KB WRAM, 64 KB of VRAM, a 96–128 byte zero-page stack, and an 8 KB-banked ROM up to 8 MB. It outputs an assembly file that `pceas` assembles into a`.pce` ROM image.

HuCC is the modern evolution of the original HuC. The legacy `huc` compiler still exists for backwards compatibility to older projects, but new projects should target HuCC exclusively.

## The Build Workflow at a Glance
1. **Write C code** in `.c` files — your game logic, plus `#include`s for runtime headers and asset directives like`#incbin`/`#incspr`.
2. **Compile** with `hucc`. It runs the lexer, preprocessor, parser, code generator, and peephole optimizer, and emits a`.s` assembly file.
3. **Assemble & link** with `pceas`. It turns the `.s` file (plus all the runtime ASM that HuCC injects) into a flat ROM binary.
4. **Run**the resulting`.pce` in an emulator (`tgemu`, Mednafen, Geargrafx) or on real hardware via a flash cart / Everdrive.

> **[NOTE] Tip: Use a Build Script**
>
> Most projects use a`Compile.bat`or a Makefile to chain these steps into one command. The standard one-liner is:

```
hucc -O2 main.c
```
For projects that use HuTrack music or need PCEAS-level control, a two-step build is required:

```
hucc -s -v -msmall -fno-recursive main.c -gC
pceas -S -l 3 -o output.pce --raw --hucc main.s
```

## The Five Things Every New HuCC Programmer Trips On
The PC-Engine is a constrained machine, and C does not behave exactly the way it does on a modern PC. These are the gotchas that bite new developers most often. Internalize them before you start your first project — they'll save you days of confused debugging.

> **[WARNING] 1. There is no floating point**
>
> HuCC has **no `float` or `double`**. None. If you need fractions — for physics, smooth movement, scaling, fades — use**fixed-point arithmetic**: scale everything by a power of two (e.g. `x * 256`), keep position in 16-bit integers, shift right when you need the integer part.

Common pattern: a 16-bit value where the high byte is "whole pixels" and the low byte is "subpixel" (1/256ths). For trigonometry, use the`trig8.h`lookup tables instead of `sin()`/`cos()`.

> **[WARNING] 2. The stack is tiny ... and overflows silently**
>
> The C zero-page stack is only **96–128 bytes**. Every local variable costs 2 bytes *even if it's a `char`*. Function arguments cost 2 bytes each. A 5-deep call chain with 4 locals per function already eats ~50 bytes.

When the stack pointer wraps past `$00` there is no trap, no error, no crash dump — it just silently corrupts compiler scratch and (with HuTrack) sound engine variables. Symptoms: "impossible" variable values, garbage rendering, audio glitches, hangs.

**Defenses:**avoid recursion (or compile with`-fno-recursive` to move locals to BSS), avoid large local arrays, promote temporaries to file-scope globals, and check `__sp` in your debugger when something gets weird.

> **[WARNING] 3.char is unsigned by default**
>
> HuCC defines `char` as**unsigned (0–255)**. This trips up code ported from other compilers in two ways:

- `-1`sentinels do not work. Storing`-1`in a`char`gives`0xFF`, and `if (c == -1)`compares`255 == -1`via integer promotion — always false. Use`0xFF`as your sentinel instead, or use `int`.
- Subtracting `char`s wraps. `(char)0 - (char)5` is `251`, not`-5`. Don't test the sign of a `char` difference; compare positions directly.

> **[WARNING] 4.const data goes in ROM, but #incbin access needs special care**
>
> **`const` arrays go to ROM** (in MPR3/MPR4 banks), NOT WRAM. A `const unsigned char lut[256]` costs zero bytes of your precious 8 KB WRAM.

However, **`#incbin` data cannot be accessed with array syntax anymore**. The compiler used to silently convert array accesses like `my_data[i]` into `farpeek()` calls — this "compiler lie" was removed so you see the actual cost. Now you must call `farpeek(addr)` or `farpeekw(addr)` manually for ROM reads, which makes the performance implications clear.

If you manually map const data into MPR2/MPR3/MPR4, you can access it as a local array (absolute address + indexing). Library functions must preserve MPR3 and MPR4 when executing.

> **[WARNING] 5. ROM is banked — and you'll see it eventually**
>
> The HuC6280 CPU only sees**64 KB of address space at a time**, divided into eight 8 KB pages selected by bank registers (MPR0–MPR7). HuCC and PCEAS handle banking automatically for code, but once your project grows past ~64 KB of data you'll start seeing`BANK`,`SIZEOF`,`farmemcpy`, and`__far`in your code.

The[Memory Reference](ref-memory.md)has the full story; the rule of thumb is: small data (lookup tables, palettes) lives near your code; big data (graphics, music, levels) lives in dedicated banks accessed via`#incbin`+ far pointers.

## What's in a Typical HuCC Project?
| File | Purpose |
| --- | --- |
| main.c | Your main()and game loop. Includes <huc.h> and project-specific headers. |
| Compile.bat/Makefile | Build script. Sets PCE_INCLUDE and invokes hucc (and optionally pceas for two-step builds). |
| hucc-config.inc | Per-project compiler config: stack size (HUCC_STACK_SZ), reserved banks, scroll regions, debug flags. |
| hucc-sound.inc | Sound driver config (only needed if you're using HuTrack music). |
| Assets/ | Indexed PNGs for #incspr/#incchr, palette files for #incpal, raw binaries for #incbin, music data, etc. |
| output.pce | Final ROM. Drag into an emulator, or flash to a cart. |

## Where to Go Next

> **[NOTE] Recommended Reading Order**
>
1. [Overview](Overview)- proper hardware, memory model, build system, and language differences.
2. [Example Projects](Examples)- start with the Obeybrew tutorials, then the shmup or scrolling demos.
3. [Graphics Functions](ref-graphics) and [Directives & Macros](ref-directives)- the two references you will use most often.
4. [Sound Functions](ref-sound) when you're ready to add music and SFX.
5. [HuCC Compiler Internals](hucc-internals)(appendix) - only if you're curious how the compiler works under the hood, or you're hunting a compiler bug.

---

## See Also
- [Overview](overview)- full hardware and toolchain reference
- [HuCC Function Index](hucc-reference)- all runtime APIs
- [Example Projects](examples) - working code to read and modify