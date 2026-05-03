# System Card — CD-ROM & Backup RAM
The functions on this page sit on top of the PC-Engine**System Card**BIOS. They are only meaningful for CD-ROM² / Super CD-ROM² / Arcade Card targets — HuCard-only builds will boot fine without them, but calls into`cd_*`or`bm_*`have nothing to talk to.

Include`<huc.h>`(which pulls in`<hucc-systemcard.h>`) and build with`hucc`targeting`.iso`output.

> **[WARNING] BRAM is CD-ROM only**
>
> The 2 KB Backup RAM bank is exposed by the System Card. Pure HuCard ROMs cannot save with`bm_*`— use the SF2-style mapper or an external save chip and roll your own format instead.

## CD-ROM Functions
cdDeclared in`<hucc-systemcard.h>`.

### Redbook Audio

#### `cd_playtrk()`
unsigned char __fastcall cd_playtrk( unsigned char start_track, unsigned char end_track, unsigned char mode );Play CD audio tracks from`start_track`through`end_track`.`mode`is one of`CDPLAY_MUTE`,`CDPLAY_REPEAT`,`CDPLAY_NORMAL`, or`CDPLAY_ENDOFDISC`. Returns 0 on success.

#### `cd_playmsf()`
unsigned char __fastcall cd_playmsf( m1, s1, f1, m2, s2, f2, mode );Play between two MSF (minute/second/frame) timestamps. Useful when the soundtrack is a single track containing multiple cues.

#### `cd_pause() / cd_unpause()`
unsigned char __fastcall __macro cd_pause( void );unsigned char __fastcall cd_unpause( void );Pause / resume audio playback.

#### `cd_fade()`
void __fastcall __macro cd_fade( unsigned char type );Fade the CDDA / ADPCM mixers.`type`selects fade speed and target channel:`CDFADE_CANCEL`,`CDFADE_PCM6`,`CDFADE_ADPCM6`,`CDFADE_PCM2`,`CDFADE_ADPCM2`.

### Loading Data Tracks

#### `cd_loaddata()`
unsigned char __fastcall cd_loaddata( unsigned char ovl_index, unsigned int sect_offset, unsigned char __far *buffer, unsigned int bytes );Read a byte range out of overlay`ovl_index`on the data track into`buffer`(a far pointer, typically a WRAM region or a known ROM bank window).`sect_offset`is the starting sector inside the overlay.

#### `cd_loadvram() / cd_fastvram()`
unsigned char __fastcall cd_loadvram( unsigned char ovl_index, unsigned int sect_offset, unsigned int vramaddr, unsigned int bytes );unsigned char __fastcall cd_fastvram( unsigned char ovl_index, unsigned int sect_offset, unsigned int vramaddr, unsigned int sectors );Stream sectors directly into VRAM.`cd_fastvram`is the bulk variant that operates in whole sectors and bypasses some BIOS bookkeeping; use it for graphics streaming.

#### `cd_loadbank()`
unsigned char __fastcall cd_loadbank( unsigned char ovl_index, unsigned int sect_offset, unsigned char bank, unsigned int sectors );Load`sectors`sectors into a specific physical bank. Useful for paging code or large data tables on the fly.

### Overlays

#### `cd_execoverlay()`
unsigned char __fastcall __macro cd_execoverlay( unsigned char ovl_index );Load the named overlay from the data track and jump into it. The current overlay's globals are wiped — use the`shared`region for state that must survive an overlay change. See[Memory Model](overview.md#memory-model)for the overlay layout.

### Misc

#### `cd_getver() / cd_status() / cd_reset() / cd_boot()`
unsigned int  __fastcall __macro cd_getver( void );unsigned char __fastcall __macro cd_status( unsigned char mode );void __fastcall __macro cd_reset( void );void __fastcall __macro cd_boot( void );`cd_getver`returns the System Card BIOS version word (high byte = major).`cd_status`queries the drive (mode`0`= drive status,`1`= subcode Q).`cd_reset`/`cd_boot`reset the drive or reboot the system.

## ADPCM
cdThe Super CD-ROM² ADPCM bank is 64 KB and is filled by transferring sectors off the data track or by streaming directly from the CD.

#### `ad_trans() / ad_read() / ad_write()`
unsigned char __fastcall __macro ad_trans( unsigned char ovl_index, unsigned int sect_offset, unsigned char nb_sectors, unsigned int ad_addr );void __fastcall __macro ad_read( unsigned int ad_addr, unsigned char mode, unsigned int buf, unsigned int bytes );void __fastcall __macro ad_write( unsigned int ad_addr, unsigned char mode, unsigned int buf, unsigned int bytes );`ad_trans`copies sectors from the CD into the ADPCM RAM.`ad_read`/`ad_write`exchange bytes between WRAM (mode`ADREAD_RAM`/`ADWRITE_RAM`) or VRAM (`ADREAD_VRAM`/`ADWRITE_VRAM`) and the ADPCM bank.

#### `ad_play() / ad_cplay() / ad_stop() / ad_stat()`
unsigned char __fastcall __macro ad_play( unsigned int ad_addr, unsigned int bytes, unsigned char freq, unsigned char mode );unsigned char __fastcall __macro ad_cplay( unsigned char ovl_index, unsigned int sect_offset, unsigned int nb_sectors, unsigned char freq );void __fastcall __macro ad_stop( void );unsigned char __fastcall __macro ad_stat( void );`ad_play`plays a buffer that is already in ADPCM RAM at`freq`(one of`ADPLAY_FREQ_5KHZ`..`ADPLAY_FREQ_16KHZ`) using`mode`=`ADPLAY_AUTOSTOP`or`ADPLAY_REPEAT`.`ad_cplay`streams directly off the CD.`ad_stop`halts;`ad_stat`returns non-zero while playing.

## Backup RAM (BRAM)
bramThe 2 KB save bank lives at`$8000`–`$87FF`on Super CD-ROM² / Arcade Card systems. BRAM uses a directory of variable-length entries identified by name; HuCC exposes it through a tiny CRUD API.

### Initialisation

#### `bm_check()`
unsigned char __fastcall bm_check( void );Verifies the BRAM signature and checksum. Returns`BM_OK`if usable, otherwise one of`BM_NOT_FORMATTED`,`BM_BAD_CHECKSUM`, or`BM_DIR_CORRUPTED`. Call this before any other`bm_*`function.

#### `bm_format()`
unsigned char __fastcall bm_format( void );Wipe and re-initialise BRAM. Destructive — only call after asking the user.

#### `bm_free()`
unsigned int __fastcall __macro bm_free( void );Returns the number of free bytes left in BRAM.

### Reading & Writing Saves

#### `bm_write()`
unsigned char __fastcall __macro bm_write( unsigned char *buffer, unsigned char *name, unsigned int offset, unsigned int length );Write`length`bytes from`buffer`into the entry called`name`, starting at`offset`within that entry. Creates the entry if it does not exist (provided there is space).

#### `bm_read()`
unsigned char __fastcall __macro bm_read( unsigned char *buffer, unsigned char *name, unsigned int offset, unsigned int length );Read`length`bytes out of`name`at`offset`into`buffer`. Returns`BM_OK`on success,`BM_NOT_FOUND`if the entry does not exist.

#### `bm_delete()`
unsigned char __fastcall __macro bm_delete( unsigned char *name );Remove an entry. Returns`BM_OK`or`BM_NOT_FOUND`.

### Status Constants
| Constant | Value | Meaning |
| --- | --- | --- |
| BM_OK | 0 | Operation succeeded. |
| BM_NOT_FOUND | 1 | No entry with that name. |
| BM_BAD_CHECKSUM | 2 | Existing data is corrupt. |
| BM_DIR_CORRUPTED | 3 | BRAM directory is unusable. |
| BM_FILE_EMPTY | 4 | Entry is zero-length. |
| BM_FULL | 5 | No room left in BRAM. |
| BM_NOT_FORMATTED | 0xFF | BRAM has never been formatted on this console. |

### Save Names
An entry name is a 12-byte fixed-width record: a 2-byte signature followed by a 10-character ASCII tag. Convention is to start the signature with`'M'`,`'X'`, or another vendor-specific byte to avoid collisions with retail games. Pad the tag with spaces.

```
unsigned char savename[12] = {
    'M', 'X',                       // signature
    'M','Y','G','A','M','E',' ',' ',' ',' '  // 10-char name
};
```

## Worked Example — Save / Load

```
#include <huc.h>

unsigned char savename[12] = { 'M','X', 'H','I','S','C','O','R','E',' ',' ',' ' };
unsigned int hiscore;

void save_score(void) {
    if (bm_check() != BM_OK) bm_format();
    bm_write((unsigned char*)&hiscore, savename, 0, sizeof(hiscore));
}

void load_score(void) {
    if (bm_check() != BM_OK) { hiscore = 0; return; }
    if (bm_read((unsigned char*)&hiscore, savename, 0, sizeof(hiscore)) != BM_OK)
        hiscore = 0;
}
```
[snippets/bram_save_demo.c](snippets/bram_save_demo.c)— full standalone CD-ROM project that saves and loads a value.
---

## See Also
- [Memory Model](overview.md#memory-model)— overlay layout and bank windows.
- [Function Index](hucc-reference.md)
- [Sound Functions](ref-sound.md)— HuTrack and PCM SFX channels.