# Stdio Functions

This section covers the buffered stream I/O surface exposed through `stdio.h`.

## Stream model

The library uses a classic `FILE` structure backed by `_iob[_NFILE]`.

Standard streams:

- `stdin`
- `stdout`
- `stderr`

Important constants:

- `BUFSIZ`
- `EOF`
- `EOL`
- `PMODE`

## Character and word I/O

- [`getc`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L41)(`FILE *stream`)
- [`ungetc`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L42)(`int c, FILE *stream`)
- [`getw`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L43)(`FILE *stream`)
- [`putc`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L44)(`int c, FILE *stream`)
- [`putw`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L45)(`int w, FILE *stream`)
- [`puts`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L46)(`const char *s`)
- [`fputs`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L47)(`const char *s, FILE *stream`)

Related macros:

- `fgetc`
- `putchar`
- `getchar`
- `ferror`
- `feof`
- `clearerr`
- `fileno`

## Formatted output

- [`printf`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L57)(`const char *fmt, ...`)
- [`fprintf`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L58)(`FILE *fp, const char *fmt, ...`)
- [`sprintf`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L59)(`char *str, const char *fmt, ...`)
- [`_errmsg`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L60)(`int nerr, const char *msg, ...`)

### Notes

- Long integer formatting is supported in the current library.
- Floating-point formatting is available through the float-enabled library variant.

## Line and block I/O

- [`gets`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L62)(`char *str`)
- [`fgets`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L63)(`char *str, int size, FILE *stream`)
- [`fread`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L64)(`void *ptr, size_t size, size_t nmemb, FILE *stream`)
- [`fwrite`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L65)(`const void *ptr, size_t size, size_t nmemb, FILE *stream`)

## Stream opening and closing

- [`fopen`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L67)(`const char *path, const char *mode`)
- [`fdopen`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L68)(`int filedes, const char *mode`)
- [`freopen`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L69)(`const char *pathname, const char *mode, FILE *stream`)
- [`popen`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L70)(`const char *command, const char *type`)
- [`pclose`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L71)(`FILE *stream`)
- [`fclose`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L72)(`FILE *fp`)
- [`fflush`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L73)(`FILE *fp`)
- [`setbuf`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L74)(`FILE *stream, char *buf`)

## Positioning

- [`fseek`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L76)(`FILE *fp, long pos, int whence`)
- [`ftell`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L77)(`FILE *fp`)
- [`rewind`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdio.h#L78)(`FILE *fp`)

Seek origins come from `unistd.h`:

- `SEEK_SET`
- `SEEK_CUR`
- `SEEK_END`
