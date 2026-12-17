# Compiler Project

> **Browser preview:** [Compiler lexical-analysis preview](https://alishah1029384756.github.io/AliShah1029384756/demos/university-compiler/) — standalone sample-data preview; not connected to the original backend.


![Course](https://img.shields.io/badge/Course-Compiler%20Construction-0ea5e9)
![Type](https://img.shields.io/badge/Type-Multi%20Deliverable-16a34a)

A multi-stage compiler coursework project covering frontend analysis and middle-end compiler processing. The repository preserves the original deliverable-oriented structure while documenting the major compiler concepts demonstrated.

## What This Project Demonstrates

- Lexical analysis and tokenization
- Grammar parsing and syntax validation
- Semantic analysis and compiler diagnostics
- Abstract Syntax Tree (AST) processing
- Intermediate representation and quadruple generation
- Optimization / middle-end processing where included in the deliverables
- Stage-wise compiler workflow

## Compiler Pipeline

```text
Source Program
     │
     ▼
Lexical Analysis
     │
     ▼
Syntax Analysis
     │
     ▼
Semantic Analysis
     │
     ▼
AST / Intermediate Representation
     │
     ▼
Intermediate Code / Quadruples
     │
     ▼
Further Compiler Processing
```

## Project Structure

```text
Compiler Project/
├── Deliverable 1 Frontend/
│   ├── Lexical Analysis/
│   ├── Syntax Analysis/
│   └── Semantic Analysis/
├── Deliverable 2 Middle-End/
│   └── Intermediate Code Generation/
│       ├── AST/
│       └── Quadruple/
├── Deliverable 3 Backend/
├── Commands.txt
└── Grammar.pdf
```

Generated compiler artifacts such as `lex.yy.c` are retained where they form part of the coursework deliverables.

## Tech Stack

- **Lex/Flex** — lexical analysis
- **Yacc/Bison** — parser-related stages where required
- **C / GCC** — compiler implementations
- **Python 3** — selected processing/optimization scripts where included

## Setup

Install the tooling required by the deliverable you want to reproduce:

- Flex/Lex
- Bison/Yacc
- GCC
- Python 3 (for scripts that require it)

A typical Flex-based workflow is:

```bash
flex lexer.l
gcc lex.yy.c -o lexer
./lexer
```

Exact commands can differ between deliverables; use `Commands.txt` and the source/test files in the relevant stage as the authoritative coursework workflow.

## Usage

Run the deliverables in their intended stage order:

1. Frontend compilation flow
2. Middle-end / intermediate-code processing
3. Backend or final-stage work where included

## Documentation Notes

This repository is intentionally kept in coursework submission structure rather than being repackaged as a production compiler. That makes individual deliverables and generated outputs easy to trace back to their course requirements.

## Limitations

- Tooling assumptions may vary by local environment.
- Not every deliverable necessarily uses the same build command.
- The project is a coursework implementation, not a production compiler toolchain.

## Future Improvements

- Add automated build scripts for each deliverable
- Add sample input programs with expected outputs
- Add a compiler architecture diagram
- Add a single reproducible build/check command

## License

Currently intended for portfolio and coursework use. Add an explicit LICENSE file if the project is later distributed for open reuse.

## Author

**Syed Muhammad Ali Naqvi**

- GitHub: https://github.com/AliShah1029384756
- LinkedIn: https://linkedin.com/in/ali-naqvi-1a9576331
