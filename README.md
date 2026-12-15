# C Programming Practice

A collection of standalone C exercises and practice programs covering fundamental programming concepts. This repository is a learning workspace rather than one integrated application.

## Topics Represented

The current source files include exercises involving:

- Loops and pattern printing
- Arrays, searching and sorting
- Strings and number manipulation
- Pointers and structures
- Student-record operations
- Basic problem-solving exercises

The exact topic and behavior of each exercise should be read from its corresponding source file.

## Compile and Run

Each exercise is an independent program. Compile one source file at a time because many files define their own `main()` function.

Example:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic X_pattern.c -o X_pattern
./X_pattern
```

For another exercise, replace `X_pattern.c` with the desired source filename and choose a matching executable name.

## Repository Organization

- Root-level `.c` files — individual practice programs.
- `daily _practice/` — additional daily practice exercises.
- Header files, where present — declarations shared by the related exercise.

## Notes

- These programs are not intended to be linked together into a single executable.
- Generated executables and object files are excluded from version control.
- Some exercises may be incomplete or experimental; check and test a source file before using it as a reference implementation.

## Author

Prajjwal Madhav Aware — [GitHub](https://github.com/PrajjwalAware)
