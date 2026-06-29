# fit-ifj-ifj20-compiler

> A compiler for **IFJ20** (a subset of the Go language) that translates source code into the **IFJcode20** intermediate language. Four-person team project.

## Overview
A complete compiler front-to-back, written in C for the course **IFJ – Formal Languages and Compilers** (FIT VUT / BUT Brno, 2020). It reads IFJ20 source on standard input and emits **IFJcode20** (a three-address intermediate code) on standard output, with the proper return codes for lexical, syntactic, semantic and runtime errors.

**IFJ20** is a teaching language modelled on a subset of **Go** — functions with multiple return values, the `int` / `float64` / `string` types, `if` / `else`, `for` loops, and a small standard library of built-in functions.

## Compiler pipeline
| Stage | Module(s) | What it does |
|-------|-----------|--------------|
| Lexical analysis | `scanner.c` | Finite-state-machine tokenizer over the input stream |
| Syntactic analysis | `parser.c` | Recursive-descent parser for statements / declarations |
| Expression parsing | `psa.c` | **Precedence** (bottom-up) analysis of expressions |
| Semantic analysis | `symtable.c` | Hash-table **symbol table** with scopes, type checking |
| Code generation | `code_gen.c` | Emits **IFJcode20** |
| Support | `stack.c`, `string.c`, `interpret.c`, `error.h` | Helper stack, dynamic string, runtime/built-in helpers, error codes |

## Build & run
```sh
make                       # produces ./prekladac_ifj20
./prekladac_ifj20 < program.go > program.ifjcode20
```

## Team / Authors
This was a **team project** with an equal 25 % split (see `rozdeleni`). Module ownership is recorded in each source file's header:

| Author | Login | Main areas |
|--------|-------|-----------|
| **Oliver Golec** | `xgolec00` | symbol table, precedence analysis, helper stack, parser, interpret |
| **Matej Hulek** | `xhulek02` | scanner, dynamic string, code generation, error handling |
| **Adam Marhefka** | `xmarhe01` | parser, symbol table, interpret |
| **Tereza Straková** | `xstrak38` | `main` / integration |

Documentation: `dokumentace.pdf`.

---

*Coursework from FIT VUT / BUT Brno — Faculty of Information Technology (course IFJ, 2020).*
*Published by Oliver Golec (`xgolec00`) with credit to the full team listed above.*
