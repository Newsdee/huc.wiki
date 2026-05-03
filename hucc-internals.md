# Appendix: HuCC Compiler Internals

This appendix is a tour of how HuCC actually works under the hood. It is **not required reading** for writing PC-Engine games — you can get to the credits screen of your shmup without ever opening this page. It is here for compiler hackers, contributors patching `src/hucc/`, and curious developers who want to understand the assembly their C produces.

HuCC is a small, mostly single-pass C compiler. It is descended from the public-domain Small-C lineage and has been extended with PC-Engine-specific code generation, a peephole optimizer, banked-ROM awareness, and the asset directives (`#incbin`,`#incspr`,`#inctile`, etc.) covered in the [Directives reference](ref-directives). The full source lives in `src/hucc/`.

## Compilation Pipeline

HuCC reads C source character-by-character and emits assembly mostly as it goes. There is no full AST in memory — each statement is parsed, code-generated, peephole-optimized, and flushed to disk before the next statement is read. This is what makes it fit comfortably into 1980s memory budgets, and why some modern C niceties (full constexpr evaluation, inline expansion across translation units, etc.) are missing.

Source`.c` → Preprocessor → Lexer → Parser (expr + stmt) → Symbol Table → Code Generator → Peephole Optimizer → Assembly`.s`The`.s`output is then handed to`pceas`, which assembles it together with the HuCC runtime (in`include/hucc/`) into a flat ROM.

**[NOTE] Module Index**
* [Lexer —`lex.c`](#lex)
* [Preprocessor —`preproc.c`](#preproc)
* [Expression Parser —`expr.c`](#expr)
* [Statement Parser —`stmt.c`](#stmt)
* [Symbol Table —`sym.c`](#sym)
* [Code Generator —`gen.c`](#gen)
* [Peephole Optimizer —`optimize.c`](#optimize)
* [Type System —`struct.c`,`enum.c`,`data.c`](#types)
* [Error Handler —`error.c`](#error)

---

============ LEX ============

## Lexer (`lex.c`)

The lexer is the first stage of the compiler. Its job is to turn a raw stream of characters into a stream of meaningful units (keywords, identifiers, numeric literals, operators, punctuation). It also strips whitespace and comments, and provides "matcher" helpers that the parser uses to consume expected syntax.

HuCC's lexer is unusually thin: there is no separate token buffer. Instead, the parser calls predicates like`match("if")`directly against the current source position, and on success the position advances. This keeps memory use low at the cost of slightly less elegant parser code.

### Key Functions

match()int match(const char *lit)Skips leading whitespace and tests whether the current source position starts with`lit`. On match, advances the position and returns 1. Used everywhere — every keyword, every operator, every punctuation token is recognized via`match()`.

blanks()void blanks(void)Consumes spaces, tabs, and triggers the preprocessor to fetch the next line of source if needed. Effectively the boundary between "raw text" and "tokens".

needsemicolon()void needsemicolon(void)Convenience wrapper: tries`match(";")`, and on failure raises the familiar "missing semicolon" error.

alpha() / numeric() / alphanum()int alpha(char c), int numeric(char c), int alphanum(char c)Character-class predicates. Used by the parser to decide where an identifier ends or whether a literal is numeric.

============ PREPROC ============
## Preprocessor (`preproc.c`)

The preprocessor runs in lockstep with the lexer — each time the lexer needs a new line, the preprocessor fetches one, expands macros, evaluates conditional directives, and resolves`#include`s. It does*not*produce a fully preprocessed file on disk before parsing begins.

### What it handles

- **File inclusion**:`#include "..."`and`#include <...>`, with the search path driven by the`PCE_INCLUDE`environment variable. Includes are tracked on a stack with maximum depth`INCLSIZ`.

- **Macro expansion**:`#define`with optional argument lists, applied via linear scan against the macro table.

- **Conditional compilation**:`#ifdef`/`#ifndef`/`#if`/`#else`/`#endif`. When a branch is skipped, the preprocessor sets a`skiplevel`flag and the lexer effectively ignores the body until the matching`#endif`.

- **Inline assembly**:`#asm`...`#endasm`blocks are passed through to the output`.s`file verbatim.

- **PCE asset directives**: HuCC-specific`#incbin`,`#incchr`,`#incspr`,`#inctile`,`#incpal`,`#incmap`,`#defpal`, etc. These are dispatched here before reaching the C parser. See the[Directives reference](ref-directives.md)for usage.

> **[WARNING] Implementation gotcha**

>

> HuCC's preprocessor does**not**support`#ifdef`inside function bodies. The conditional logic operates at line-fetch time, but the parser is already inside a statement context and will get confused. Use a runtime`if`check (with a flag set at startup) instead.

### Key Functions

cpp()int cpp(int subline)The "C Pre-Processor" loop. Scans the current line for known macro identifiers and substitutes them inline, recursing through nested expansions.

doinclude()void doinclude(void)Implements`#include`. Pushes the current file onto the include stack and opens the new file. Errors out if nesting depth exceeds`INCLSIZ`.

doifdef() / doif()void doifdef(bool ifdef), void doif(void)Evaluates conditional directives and toggles`skiplevel`accordingly.

addmac()void addmac(void)Implements`#define`: parses the macro name, optional argument list, and replacement text, then appends a new entry to the macro table.

doasm()void doasm(void)Implements`#asm`. Switches to a pass-through mode where lines are copied to the output`.s`until`#endasm`.

============ EXPR ============

## Expression Parser (`expr.c`,`primary.c`,`const.c`)

The expression parser is a textbook**recursive-descent parser**. Each operator-precedence level has a dedicated function, and higher-precedence functions are called from inside lower-precedence ones. The naming convention is`heir1`through`heir11`, where*higher numbers mean higher precedence*(evaluated first).

### Precedence Hierarchy

| Level | Operators | Description |
| --- | --- | --- |
| heir1 | =,+=,-=, … | Assignment (lowest) |
| heir1a | ? : | Ternary |
| heir1b | || | Logical OR (short-circuit) |
| heir1c | && | Logical AND (short-circuit) |
| heir2 | | | Bitwise OR |
| heir3 | ^ | Bitwise XOR |
| heir4 | & | Bitwise AND |
| heir5 | ==,!= | Equality |
| heir6 | <,>,<=,>= | Relational |
| heir7 | <<,>> | Bit shifts |
| heir8 | +,- | Additive |
| heir9 | *,/,% | Multiplicative |
| heir10 | ++,--,!,&,*(deref) | Unary / dereference |
| heir11 | ( ),[ ],.,-> | Primary / member access (highest) |

### Key Functions

expression()void expression(int comma)Public entry point. Starts the descent at`heir1`(the lowest precedence). The`comma`argument controls whether the comma operator is honored (yes inside a`for(;;)`, no inside a function-call argument list).

rvalue()void rvalue(LVALUE *lval)Once the parser identifies a symbol or constant,`rvalue()`emits the I-codes that load that value into the virtual primary register.

store()void store(LVALUE *lval)The counterpart to`rvalue()`: emits I-codes that write the primary register back to the memory location described by an`LVALUE`.

is_unsigned()static int is_unsigned(LVALUE *lval)Decides whether a comparison or division should use the signed or unsigned codepath. Critical because the HuC6280 (a 65C02 derivative) handles signed and unsigned arithmetic with different instruction sequences.

> **[NOTE] Howa + b * cis parsed**

>

> Recursive descent automatically produces correct precedence:

1. `heir1`calls down through the levels until`heir8`(additive). It sees`a`, then`+`, and recurses for the right side.

2. The right-side recursion enters`heir9`(multiplicative), which finds`b * c`.`*`has higher precedence than`+`, so it is consumed here.

3. I-codes emitted: load`b`, load`c`, multiply; then load`a`, add the saved product.

============ STMT ============

## Statement Parser (`stmt.c`,`while.c`,`function.c`)

While the expression parser handles "math", the statement parser handles "flow". It recognizes control structures (`if`,`while`,`do`,`for`,`switch`,`break`,`continue`,`return`,`goto`) and translates each into a pattern of generated labels and conditional branches.

### Key Functions

statement()int statement(int func)Public entry point. Decides whether the upcoming token starts a compound block (`{ … }`), a control statement, a declaration, or a bare expression statement, and dispatches accordingly.

stdecl() / doldcls()int stdecl(void), int doldcls(int stclass)Handle in-function variable declarations. They detect storage class (`static`,`auto`,`register`) and call into the symbol table to allocate stack or BSS space.

doif() / dowhile() / dofor()void doif(void), void dowhile(void), void dofor(void)Implement the primary control structures. Each generates a unique label, emits the test, places the body, and finishes with the appropriate jump-back / fall-through pattern.

doswitch() / dumpswitch()void doswitch(void), void dumpswitch(int *ws)Implement`switch`. To avoid the cost of a chain of`if`s,`dumpswitch()`emits a**jump table**in ROM keyed by case value, giving O(1) branching.

dogoto() / dolabel()void dogoto(void), void dolabel(char *name)Implement`goto`and labels. Notably, jumping between scopes requires a stack-pointer correction (`modstk`) so that local variable offsets stay valid.

> **[NOTE] Switch jump-table optimization**

>

> For a`switch`with dense, small case values HuCC emits something like:

```

1. range-check (val  low && val  high)

2. (val - low) × 2    table offset

3. JMP indirect through table[offset]

```

This is significantly faster than comparing each case sequentially, especially on a 7.16 MHz CPU.

============ SYM ============

## Symbol Table (`sym.c`,`initials.c`)

The symbol table is the compiler's memory of meaning. While the lexer sees tokens and the parser sees structure, the symbol table tracks*identifiers*— what they refer to, what their type is, where they live. There are two parallel tables: one for globals (functions and file-scope variables) and one for locals.

- **Global symbols**get fixed addresses in BSS, in a data section, or as ROM labels.

- **Local symbols**get a relative offset from the C stack pointer (`__sp`in zero page).

- Every entry records an**identity**:`VARIABLE`,`ARRAY`,`POINTER`, or`FUNCTION`.

### Key Functions

declglb()int declglb(char typ, char stor, TAG_SYMBOL *mtag, int otag, int is_struct)Processes a global declaration: handles pointer levels, array dimensions, and struct tags; computes the total memory required; and registers the symbol via`addglb()`.

declloc()void declloc(char typ, char stclass, int otag)Processes a local declaration. Allocates space on the zero-page stack (or in BSS, for`static`locals — these are linked to a hidden global).

addglb() / addloc()SYMBOL *addglb(...), SYMBOL *addloc(...)Low-level "append to table" routines. They check for name collisions and enforce the upper bounds`ENDGLB`and`ENDLOC`.

findglb() / findloc()SYMBOL *findglb(char *sname), SYMBOL *findloc(char *sname)Lookup. Whenever the parser sees a name in an expression, these are called to recover the`SYMBOL`record. Locals are searched first, then globals — giving the standard C scope rule.

initials()bool initials(char *symbol_name, int type, int identity, int dim, int otag)Handles the initializer list (`= { ... }`) on a global or static declaration. Initializer data is queued for emission into the data section of the final ROM.

============ GEN ============

## Code Generator (`gen.c`,`code.c`)

The code generator is where compiler-level abstractions meet PC-Engine reality. Rather than emitting raw 6502 mnemonics directly, it generates intermediate**I-codes**that are queued for the peephole optimizer.

HuCC operates against a*virtual register model*. The actual HuC6280 only has A, X, Y, and a stack pointer, so the compiler models its work in terms of two abstract operands and uses zero-page locations as backing storage:

**Primary register**  

Holds the result of the current expression. Backed by a fixed pair of zero-page bytes. Loads, return values, and the left operand of binary operators all land here.**Secondary register**  

Holds the right operand of a binary operation. Materialized by popping the C stack right before the operation runs (e.g. add, multiply, compare).

### Key Functions

getmem() / putmem()void getmem(SYMBOL *sym), void putmem(SYMBOL *sym)The fundamental load/store ops.`getmem()`loads a symbol's value into the primary register;`putmem()`writes the primary register back to that symbol's address.

gpush() / gpop()void gpush(void), void gpop(void)Save/restore the primary register on the C stack. Required when evaluating sub-expressions like`(a + b) * (c + d)`, where the first sum has to be parked while the second sum is computed.

gcall() / gmacro()void gcall(char *sname, int nargs), void gmacro(char *sname, int nargs)Emit a function call (`gcall`) or a macro expansion (`gmacro`), handling argument passing on the C stack. Many HuCC runtime functions are actually`gmacro`-expanded for speed.

jump() / testjump()void jump(int label), void testjump(int label, int ft)Emit unconditional and conditional branches.`testjump()`tests the current primary register and jumps based on truthiness — the building block for every`if`,`while`, and short-circuit operator.

modstk()int modstk(int newstkp)Adjusts the C stack pointer. Called on entry/exit of every scope that has locals, on`goto`across scopes, and on`return`.

> **[NOTE] Howx = a + bbecomes assembly**

>

> ```

getmem(a)     ; primary  a

gpush()       ; push primary onto C stack

getmem(b)     ; primary  b

gadd()        ; pop secondary, primary  secondary + primary

putmem(x)     ; *x  primary

```

The peephole optimizer (next section) often collapses sequences like this — for instance, by replacing`gpush; getmem; gadd`with a direct "add memory to primary" idiom when the operand is simple.

============ OPTIMIZE ============

## Peephole Optimizer (`optimize.c`)

The optimizer is the final filter before assembly is written. The code generator does not emit`.s`directly; instead it pushes I-codes into a small queue. The optimizer scans short windows ("peepholes") of that queue, looking for patterns that can be replaced with shorter or faster sequences.

This is where most of HuCC's performance wins live. A naïvely generated`x = a + 1`would be six I-codes; after peephole it can become two assembly instructions.

### Optimization Categories

- **Redundant load/store removal.**A store immediately followed by a load of the same address becomes just a save.

- **Constant folding.**When both operands of a binary op are compile-time constants, the result is computed at compile time.

- **Strength reduction.**Multiplication by a power of two becomes a shift; division by 256 becomes a byte-swap.

- **Idiom recognition.**Common sequences like "load address, push, load value, store-indirect" collapse to a single addressing-mode store.

- **Operand reordering.**When safe (commutative operators, no side effects), operands are swapped to enable a shorter encoding.

### Key Functions

push_ins()void push_ins(INS *ins)Adds an I-code to the peephole queue. Called by every`gen.c`emitter.

try_swap_order()void try_swap_order(int linst, int lseqn, INS *operation)Attempts to swap the order of recently emitted instructions when the swap is provably safe and produces a shorter codepath.

flush_ins()void flush_ins(void)The "commit" point. Drains the peephole queue, runs the final pattern-matching passes, and calls`gen_asm()`on each surviving I-code.

gen_asm()void gen_asm(INS *inst)The actual emitter. Translates a single optimized I-code into one or more lines of`pceas`assembly mnemonics in the output`.s`file.

============ TYPES ============

## Type System (`struct.c`,`enum.c`,`data.c`)

HuCC supports a compact subset of C's type system. There are no floats, no`long`, no bitfields, no anonymous structs, and no pass-by-value structs. What it does support —`char`,`int`, pointers, arrays, named`struct`s, and`enum`s — is enough to write significant games.

### Structures

A`struct`is a layout template, not a runtime object. The compiler computes a fixed**byte offset**for each member at declaration time. Member access is then a constant-offset add against a base address.

- Members are laid out contiguously, in declaration order.

- There is**no padding**: a`char`followed by an`int`places the`int`at offset 1 (HuCC packs aggressively because the 65C02 has no alignment requirements).

- Structs are passed and returned by pointer only. There is no implicit copy.

### Enumerations

Enums are pure compile-time integer constants. The names are substituted at parse time and have zero runtime cost.

### Key Functions

define_struct()int define_struct(char *sname, int storage, int is_struct)Registers a new struct definition in the global tag table and reserves a tag index for it. Other symbols reference structs by tag.

add_member()void add_member(char *sname, char identity, char type, int offset, int storage_class, int otag, int ptr_order, int funcptr_type, int funcptr_order, int arg_count)Appends a member to the current struct definition. Records the offset, increments the running total size, and links any nested struct/function-pointer information.

> **[NOTE] Memory layout example**

>

> ```

struct Point {

    char x;   /* offset 0, size 1 */

    int  y;   /* offset 1, size 2 */

};            /* total size: 3 bytes (no padding) */

```

============ ERROR ============

## Error Handler (`error.c`)

The error handler is the central reporting facility. It distinguishes**errors**(which prevent a valid binary from being produced) from**warnings**(which print but don't fail the build).

### Error vs Warning

- **Error**— a critical issue (missing semicolon, type mismatch, undeclared identifier). Sets the "compilation failed" flag, which suppresses final output. Usually accompanied by a parser-level synchronization step that skips to the next`;`or`}`so multiple errors can be reported in a single run.

- **Warning**— a non-fatal concern (truncated integer, signed/unsigned mismatch, deprecated form). Compilation continues and a`.pce`is still produced.

### Key Functions

error()void error(char *message)Reports a fatal-to-this-unit error with the current line number. Marks the compilation unit as failed.

warning()void warning(int level, char *message)Reports a non-fatal warning. The`level`argument controls whether the message is shown at the user's current verbosity setting.

---

## See Also

- [Overview](overview.md)— hardware, memory model, and high-level build system

- [New? Start Here](getting-started.md)— gotchas list for new HuCC programmers

- [Directives & Macros](ref-directives.md)— the asset and inline-assembly directives that the preprocessor handles

- `src/hucc/`— the actual compiler source, if you want to read along