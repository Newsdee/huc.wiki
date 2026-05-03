# Utility Tools
The`src/tools/`directory contains utility programs for asset conversion, compression, and development workflows. All tools are built when you run`make`in the repository root.

## pce2png — VRAM Dump to Image
Converts memory dumps from an emulator into PCX/BMP/PNG bitmaps. Useful for debugging VRAM layout and verifying graphics output.

### Usage

```
pce2png [inopt] [outopt]

# Input options
-vdc <file>     Binary file of VDC data
-vde <file>     Binary file of VCE data
-pal <n>        Write bitmap in palette N from VCE data
-bat <w> <h>    Set BAT size in tiles and dump screen image
-spr <w> <h>    Set SPR size and dump VDC data as sprites
-vdcbegin <n>   Starting offset into VDC data (bytes)
-vdcdelta <n>   Amount to add to get to next CHR or SPR

# Output options
-w <n>          Pixel width of output (power of 2)
-h <n>          Pixel height of output (power of 2)
-out <file>     Filename to save output bitmap
```

### Example

```
# Dump VDC screen with 32x28 tile BAT
pce2png -vdc vram.bin -bat 32 28 -out screen.png

# Dump sprite palette 0
pce2png -vdc vram.bin -vde vce.bin -pal 0 -w 256 -h 256 -out sprites.png
```

> **[NOTE] Note**
>
> Both VDC and VCE memory need to be dumped for full-color output. When not using a BAT, raw memory can be rendered into any one of the VCE's 32 palettes (0–15 background, 16–31 sprite).

## wav2vox — WAV to ADPCM
Converts WAV audio files to ADPCM VOX format for PC-Engine ADPCM playback. ADPCM provides higher quality audio than PSG but requires CD-ROM hardware.

### Usage

```
wav2vox input.wav output.vox
```

### Notes
- Input WAV should be mono, 8-bit or 16-bit, 11025 Hz or 22050 Hz
- Output is ADPCM-compressed data suitable for`adpcm_play()`
- ADPCM is only available on CD-ROM systems (not HuCard)

## mod2mml — MOD to MML ConverterConverts Protracker MOD tracker files to SimpleTracker MML (Music Macro Language) format. Useful for porting existing tracker music to PC-Engine.

### Features
- Auto-detection of note length from sample size and pitch
- Automated extraction of custom waveforms from samples
- Partial auto-detection of volume envelopes
- User-definable mapping of waveform and percussion instruments
- Per-instrument transposition and volume control

### Usage

```
mod2mml input.mod output.mml
```

## sym2inc — Symbol ExtractorExtracts symbol names from a PCEAS`.SYM`file and creates a`.S`file suitable for including in another project. Primary use: overlay programs calling functions and using variables defined in shared library code.

### Usage

```
sym2inc [options] filename.s2i

# Options
-h    Print help message
```

### Example

```
# Create a symbol list file
echo _main > symbols.s2i
echo _player_x >> symbols.s2i
echo _score >> symbols.s2i

# Extract symbols and generate include file
sym2inc symbols.s2i > shared_symbols.s

# Include in your assembly
#include "shared_symbols.s"
```

## Other Tools

### hulz — LZSS Compressor
LZSS compression utility for packing data. Useful for reducing ROM size.

### mml — MML Compiler
Compiles MML (Music Macro Language) files to SimpleTracker binary or Squirrel MML format. Derived from Develo CD toolchain.

### pcxtool — PCX Image Tool
Utility for manipulating PCX image files. Used for asset pipeline processing.

## Building Tools

```
# Build all tools
make

# Build only tools
cd src/tools
make

# Build individual tool
cd src/tools/pce2png
make
```

## Asset Pipeline Workflow
Typical workflow for converting assets to PC-Engine format:

1. **Create artwork**in your preferred editor (Aseprite, GIMP, Photoshop)
2. **Export as indexed PNG**(8-bit or 4-bit with palette). 32-bit RGBA causes compile-time errors.
3. **Convert audio**with`wav2vox`for ADPCM, or`mod2mml`for tracker music
4. **Include in source**using`#incspr`,`#incchr`,`#incpal`,`#incbin`directives
5. **Debug with**`pce2png`to verify VRAM layout

> **[WARNING] Important: Indexed PNG Required**
>
> HuCC's`#incspr`,`#incchr`,`#incpal`,`#inctile`, and`#inctile_ex`directives**require indexed/paletted PNG files**(8-bit or lower with a color table). 32-bit RGBA PNGs cause the error`Unsupported or invalid .PNG picture format!`at compile time.

### Converting to Indexed PNG

```
# Python PIL
img.convert("P", palette=Image.ADAPTIVE, colors=16).save("out.png")

# ImageMagick
magick convert input.png -colors 16 PNG8:output.png

# Aseprite
# Set Color Mode to Indexed before export
```

---

## See Also
- [Overview](overview.md)— Platform introduction and memory model
- [Function Index](hucc-reference.md)— Complete API documentation
- [Example Projects](examples.md)— Compilable sample code
- [Index](index.md)— Documentation navigation