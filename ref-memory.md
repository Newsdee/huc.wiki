# Memory Functions
Reference for memory manipulation, string operations, and ROM access.

### String Operations

#### `strlen()`
unsigned int __fastcall strlen( char *source );Return string length (max 255 characters).

#### `strcpy() / strcat()`
void __fastcall strcpy( char *destination, char *source );void __fastcall strcat( char *destination, char *source );Copy/concatenate strings.**Non-standard:**return`void`(do not use return value).

#### `strcmp() / strncmp()`
int __fastcall strcmp( char *string1, char *string2 );int __fastcall strncmp( char *string1, char *string2, unsigned int count );Compare strings. Returns 0 if equal, positive if string1 > string2, negative if string1 < string2.

#### `memcpy() / memset()`
void __fastcall memcpy( unsigned char *destination, unsigned char *source, unsigned int count );void __fastcall memset( unsigned char *destination, unsigned char value, unsigned int count );Memory copy/set. Implemented via TII for speed. Keep count < 16 in time-critical code (delays interrupts).

### Far Memory (ROM Access)

#### `farmemcpy()`
void __fastcall farmemcpy( unsigned char *destination, unsigned char __far *source, unsigned int count );Bulk copy from ROM (far pointer) to WRAM. Uses TII block transfer. Maps MPR3/4, performs transfer, restores MPR.

#### `farpeek() / farpeekw()`
unsigned char __fastcall farpeek( void __far *addr );unsigned int __fastcall farpeekw( void __far *addr );Read byte/word from ROM via far pointer.

#### `farset_mpr2() / farset_mpr34()`
void * __fastcall __macro farset_mpr2( void __far *addr );void * __fastcall __macro farset_mpr34( void __far *addr );Set MPR bank for far access.**Gotcha:**Return value cannot be assigned (macro return-type bug). Use`farmemcpy()`instead for bulk reads.

### Direct Memory Access (Near Pointers)
For reading and writing 16-bit logical addresses (anywhere visible in the current MPR0–MPR7 mapping), HuCC provides`peek`/`poke`macros. These are the near-pointer counterparts to`farpeek`/`farpeekw`and are used for poking hardware registers, scratchpads in WRAM, and zero-page locations.

#### `peek() / peekw()`
unsigned char __fastcall __macro peek( unsigned int addr );unsigned int  __fastcall __macro peekw( unsigned int addr );Read a byte (`peek`) or 16-bit word (`peekw`) from a logical address. The address is interpreted in the current MPR mapping; for ROM data outside the currently-mapped banks, use`farpeek`/`farpeekw`instead.

#### `poke() / pokew()`
void __fastcall __macro poke( unsigned int addr, unsigned char with );void __fastcall __macro pokew( unsigned int addr, unsigned int with );Write a byte (`poke`) or 16-bit word (`pokew`) to a logical address.

> **[WARNING] Use sparingly**
>
> `peek`/`poke`bypass HuCC's symbol checking — typos and stale addresses fail silently. Prefer typed C variables or`volatile`declarations for hardware registers when possible. Never`poke`into MPR1 (`$2000`–`$3FFF`) below`$2100`unless you know exactly which zero-page locations belong to HuCC's runtime, the C stack, or HuTrack.

[snippets/peek_poke_demo.c](snippets/peek_poke_demo.c)— minimal write-then-read-back demo.
### Random Numbers

#### `srand() / rand() / rand8()`
void __fastcall __macro srand( unsigned char seed );unsigned int __fastcall rand( void );unsigned char __fastcall rand8( void );Initialize and generate pseudo-random numbers.`rand()`returns 0–32767,`rand8()`returns 0–255.

#### `random() / random8()`
unsigned char __fastcall random( unsigned char limit );unsigned char __fastcall random8( unsigned char limit );Return random number in range 0 to`limit-1`.

---

## See Also
- [Function Index](hucc-reference.md)— Overview of all HuCC functions