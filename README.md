# ft_printf

A small C static library that reimplements the core behavior of the standard `printf` function for the conversion specifiers required by the 42 School `ft_printf` project.

The implementation parses a format string, retrieves variadic arguments with `<stdarg.h>`, writes output directly with `write(2)`, and returns the number of characters written.

> This repository is an educational 42 School project. It is a library rather than a standalone executable, so it does not include an application entry point or a built-in test runner.

## Features

- Variadic function interface through `ft_printf(const char *str, ...)`.
- Format-string parsing with support for:
  - `%c` — character
  - `%s` — string
  - `%p` — pointer address with a `0x` prefix
  - `%d` and `%i` — signed decimal integers
  - `%u` — unsigned decimal integers
  - `%x` — lowercase hexadecimal
  - `%X` — uppercase hexadecimal
  - `%%` — literal percent sign
- Modular conversion helpers for characters, strings, signed and unsigned integers, hexadecimal values, and addresses.
- Static library output: `libftprintf.a`.
- Strict compiler flags: `-Wall -Wextra -Werror`.
- No use of the standard `printf` function or external formatting libraries.
- `(null)` output for null string arguments.

## Supported conversions

| Conversion | Behavior |
| --- | --- |
| `%c` | Writes one character. |
| `%s` | Writes a string; a null string is rendered as `(null)`. |
| `%p` | Writes `0x` followed by the address in lowercase hexadecimal. |
| `%d` / `%i` | Writes a signed decimal integer. |
| `%u` | Writes an unsigned decimal integer. |
| `%x` | Writes an unsigned hexadecimal integer using lowercase digits. |
| `%X` | Writes an unsigned hexadecimal integer using uppercase digits. |
| `%%` | Writes a literal `%`. |

## Tech stack

- **Language:** C
- **Build system:** GNU Make
- **Compiler:** `cc`
- **Runtime interfaces:** POSIX `write`, variadic arguments from `<stdarg.h>`
- **Artifact:** static archive `libftprintf.a`

No framework, database, external dependency, Docker configuration, environment variables, or network service is used by this project.

## Architecture

`ft_printf` scans the format string and dispatches each conversion to a dedicated output helper. The helpers recursively print numeric values where appropriate and return character counts that are accumulated by the top-level function.

```mermaid
flowchart LR
    A[Caller] --> B[ft_printf]
    B --> C{Format character}
    C -->|c| D[ft_putchar]
    C -->|s| E[ft_putstr]
    C -->|d / i| F[ft_putnbr]
    C -->|u| G[ft_unsigned_putnbr]
    C -->|x / X| H[ft_puthex]
    C -->|p| I[ft_putstr("0x") + ft_putadr]
    C -->|%| D
    D --> J[write stdout]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
```

## Project structure

```text
42-Cursus-ft_printf/
├── README.md          # Project documentation
├── en.subject.pdf     # 42 School project subject
└── src/
    ├── Makefile       # Build and cleanup targets
    ├── ft_printf.h    # Public declarations and required headers
    ├── ft_printf.c    # Format parser and conversion dispatcher
    ├── ft_putchar.c   # %c and literal character output
    ├── ft_putstr.c    # %s string output
    ├── ft_putnbr.c    # %d and %i signed integer output
    ├── ft_unsigned_putnbr.c # %u unsigned integer output
    ├── ft_puthex.c    # %x and %X hexadecimal output
    └── ft_putadr.c    # %p address output
```

## Prerequisites

The repository does not declare minimum tool versions. You need:

- A C compiler available as `cc`.
- GNU Make.
- A POSIX-compatible environment providing `unistd.h` and `write`.

The Makefile compiles with:

```text
-Wall -Wextra -Werror
```

## Build the library

From the repository root:

```bash
make -C src
```

Or from inside `src`:

```bash
cd src
make
```

A successful build is intended to produce:

```text
src/libftprintf.a
```

### Make targets

| Command | Description |
| --- | --- |
| `make -C src` | Build the static library. |
| `make -C src clean` | Remove object files. |
| `make -C src fclean` | Remove object files and `libftprintf.a`. |
| `make -C src re` | Clean and rebuild the library. |

> **Build note:** the current `src/Makefile` contains a trailing semicolon in the `OBJ` assignment. If your `make`/`ar` invocation treats that semicolon as part of the final object-file name, remove the semicolon so the line ends after `$(SRC:.c=.o)` before building.

## Use the library

Include the project header and link the archive when compiling your own C program:

```c
#include "ft_printf.h"

int main(void)
{
    int number;

    number = 42;
    ft_printf("Hello, %s!\n", "world");
    ft_printf("Character: %c\n", 'A');
    ft_printf("Signed: %d\n", number);
    ft_printf("Unsigned: %u\n", 4294967295u);
    ft_printf("Hexadecimal: %x / %X\n", 255, 255);
    ft_printf("Address: %p\n", &number);
    ft_printf("Percent: %%\n");
    return (0);
}
```

Compile and run it from the repository root:

```bash
cc -Wall -Wextra -Werror main.c src/libftprintf.a -I src -o test_printf
./test_printf
```

### API

```c
int ft_printf(const char *str, ...);
```

- `str`: format string containing literal text and supported conversion specifiers.
- `...`: arguments corresponding to the conversion specifiers.
- **Return value:** the number of characters written, or `-1` when the initial output check fails.

## Testing

No automated test suite or test target is present in the repository. For manual validation, compare equivalent calls to the system `printf` and `ft_printf`, including:

- Empty and long format strings.
- Multiple conversions in one format string.
- Zero, negative, maximum, and minimum integer values.
- Null strings and pointer values.
- Lowercase and uppercase hexadecimal output.
- Literal percent signs.
- Return-value comparisons.

Example comparison:

```c
printf("Number: %d, Hex: %x\n", 42, 42);
ft_printf("Number: %d, Hex: %x\n", 42, 42);
```

## Configuration and deployment

There is no runtime configuration, database, server, container setup, or deployment process in this repository. The deliverable is the locally built static archive `src/libftprintf.a`, which can be linked into another C program.

## Troubleshooting

### `make` cannot find an object file ending in `;`

Check the `OBJ` assignment in `src/Makefile`. The current line includes a trailing semicolon. Remove it if your toolchain includes it in the archive command, then rebuild:

```bash
make -C src fclean
make -C src
```

### `ft_printf.h: No such file or directory`

Add the `src` directory to the include path when compiling a consumer program:

```bash
-I src
```

### Warnings are treated as errors

The project uses `-Wall -Wextra -Werror`. Fix compiler warnings rather than removing the flags so the build remains consistent with the repository configuration.

## Contributing

Contributions and educational improvements are welcome.

1. Fork the repository.
2. Create a focused branch:

   ```bash
   git checkout -b improve-description
   ```

3. Make and review your changes.
4. Build the library with `make -C src` and manually test affected conversions.
5. Commit with a clear message.
6. Push the branch and open a pull request describing the change and validation performed.

When changing conversion behavior, include reproducible comparison cases against the system `printf` where applicable.

## Roadmap

No formal roadmap is defined in the repository. Possible future improvements should be proposed in an issue before implementation, such as adding an automated comparison test suite or extending format handling beyond the currently implemented conversions.

## Author

**Abdilah Chemlal**

- GitHub: [@A-chem](https://github.com/A-chem)

## License

No license file is currently present in the repository. Until a license is added, reuse and distribution permissions are not explicitly specified.

## Acknowledgments

- Developed as part of the [42 School](https://42.fr/) curriculum.
- The included `en.subject.pdf` contains the project subject used as the educational reference.
