# Sound Functions
Reference for audio functions, including PSG and ADPCM hardware access, and the HuTrack music engine.

### PSG (Programmable Sound Generator)
The PC-Engine has a 5-channel PSG. Channels 1–4 are tone, channel 5 is noise.

#### `psg_set_channel()`
void __fastcall psg_set_channel( unsigned char channel );Select PSG channel (0–4).

#### `psg_set_frequency()`
void __fastcall psg_set_frequency( unsigned int frequency );Set channel frequency. Formula:`frequency = 214000 / pitch`.

#### `psg_set_volume()`
void __fastcall psg_set_volume( unsigned char volume );Set channel volume (0 = mute, 15 = max).

#### `psg_set_waveform()`
void __fastcall psg_set_waveform( unsigned char waveform );Set waveform: 0 = square, 1 = triangle, 2 = sawtooth, 3 = noise.

### ADPCM
ADPCM is available on CD-ROM systems for high-quality audio. HuCard systems do not have ADPCM hardware.

#### `adpcm_play()`
void __fastcall adpcm_play( unsigned int address, unsigned int length );Start ADPCM playback from ROM address.

### HuTrack Integration
HuTrack is a music engine for PC-Engine. Integration requires:

1. Include`HuTrack.c`and`HucSFX.c`textually (not as separate TUs)
2. Add HuTrack ASM to`hucc-final-extra.asm`
3. Set`HUTRACK_HOME`and prepend to`PCE_INCLUDE`

```
// HuTrack init sequence
HuTrack_Init();
getDataPtr(song_symbol);
QueueSong(song_symbol);
PlaySong(0);
```

> **[WARNING] Warning: Textual Includes Required**
>
> `HuTrack.c`and`HucSFX.c`must be`#include`d into the main translation unit. Listing them as separate compilation units causes duplicate label errors because ASM symbols are already injected via`hucc-final-extra.asm`.

---

## See Also
- [Function Index](hucc-reference.md)— Overview of all HuCC functions