# rascom

**Compiler for the RasCode systems programming language**

`rascom` is a self-contained compiler for RasCode — a C-like systems language designed for explicit control and low-level programming.  
The compiler is written in C and includes its own assembler and linker components.

> **Status: Pre-v0.1 (active development)**  
> Core pipeline works for many programs. Some advanced features are experimental or incomplete.  
> Documentation is being kept honest and aligned with the real compiler behavior.

---

## What RasCode Is

RasCode is a systems programming language with its own syntax and semantics. It is **not** C, even though some ideas look familiar.

Key characteristics visible in the implementation:

- Ahead-of-time compilation to native x86-64
- No garbage collector
- Explicit control flow and memory operations
- Custom syntax (`fnc`, `get`, `show`, `group`, `arr{...}`, `map->...`, etc.)
- Optional runtime memory safety checks (bounds checking, canaries, basic use-after-free detection)
- Built-in functions for memory, strings, math, time, and system operations

---

## Compiler Architecture (from source)

The compiler implements a full pipeline:

| Stage              | File(s)                          | Notes                          |
|--------------------|----------------------------------|--------------------------------|
| Lexer              | `src/lexer.c`                    | Full tokenization              |
| Parser             | `src/parser.c`                   | Recursive descent + AST        |
| AST                | `include/ast.h`, `src/ast.c`     | Rich node types                |
| Semantic Analysis  | `src/analyzer.c`                 |                                |
| Optimizers         | `src/optimizer*.c`, SIMD pass    | Multiple passes, varying maturity |
| Code Generation    | `src/codegen.c` (~6500 lines)    | x86-64 generation              |
| Assembler          | `src/assembler.c`                | Custom x86-64 assembler        |
| Linker             | `src/linker.c`                   | Custom ELF linker              |
| Runtime + Safety   | `src/memory_safety.c` + runtime/ | Bounds checks, allocation tracking |

The project also includes a custom build tool (`Box` / `Boxfile`).

---

## Current Reality

**Working well enough for experiments:**
- Functions, variables, basic types
- Control flow (`if`/`or`/`else`, `while`, `loop`)
- Arrays and groups (structs)
- Basic maps
- Many builtins (`@alloc`, `@poke`, `@peek`, `@memcpy`, `@clock`, etc.)
- String interpolation and I/O

**Experimental / Incomplete:**
- Full memory safety guarantees
- Advanced optimizations and SIMD
- Concurrency and some runtime features
- Complete standard library

The goal of v0.1 is simple:  
**What the documentation claims should actually compile and run correctly.**

---

## Quick Start

### Requirements
- Linux x86-64
- `gcc`
- `nasm` (still used in some paths)

### Build

```bash
git clone https://github.com/ahamedrashid-me/rascom.git
cd rascom
./Box          # uses the included Box-Build system
```

### Compile a program

```bash
./rascom hello.ras -o hello
./hello
```

### Minimal Example

```ras
fnc main[]::int {
    show["Hello from RasCode\n"];
    get[0];
}
```

More examples and the full language reference are in the [`docs/`](docs/) directory.

---

## Documentation Policy

Documentation is maintained with one rule:

> If the docs and the compiler disagree, the **compiler currently wins**.  
> That disagreement is treated as a bug to fix.

See especially:
- [`docs/STATUS.md`](docs/STATUS.md) — honest feature matrix
- [`docs/23-LIMITATIONS.md`](docs/23-LIMITATIONS.md) — known gaps

---

## Author

**Ahamed Rashid**  
Solo project, built continuously since 2023.

GitHub: [ahamedrashid-me](https://github.com/ahamedrashid-me)

---

**RasCode** — stay close to the metal.
