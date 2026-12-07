# CLAUDE.md

## Repository Overview

Introductory C programming exercises (`*.c`, `10.svetInfo.h`, `cTemplate.txt`) and a Bulgarian GitPitch / Reveal.js slideshow on C++ strings (`strings/`).

## Build & Run

Each `.c` file is a standalone program compiled directly with a C compiler (no build system required):

```bash
gcc -Wall -Wextra intro.c -o intro && ./intro
```

`10.CreatingHeaderFile.c` includes the local header `10.svetInfo.h` in the repository root.

## Conventions

- Keep `README.md` bilingual (`Български` and `English`) with matching content in both sections.
- Ask before modifying the folder/file tree in `README.md`, and keep every level strictly sorted alphabetically.
- Do not commit compiled binaries (`*.exe`, `*.out`, `*.o`, `a.out`) or editor swap files (`*.swp`).
- Use the local GitHub no-reply commit email (`git config --local user.email`) and avoid adding `Co-Authored-By` trailers.
- Avoid putting real personal data (full legal name, birth year, personal paths, credentials) in lesson files.
