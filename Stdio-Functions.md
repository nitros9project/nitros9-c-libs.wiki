# Stdio Functions

This section covers the buffered stream I/O surface exposed through `stdio.h`.

Current declarations: [`include/stdio.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/stdio.h)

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

- `getc`(`FILE *stream`)
- `ungetc`(`int c, FILE *stream`)
- `getw`(`FILE *stream`)
- `putc`(`int c, FILE *stream`)
- `putw`(`int w, FILE *stream`)
- `puts`(`const char *s`)
- `fputs`(`const char *s, FILE *stream`)

Related macros:

- `fgetc`
- `putchar`
- `getchar`
- `ferror`
- `feof`
- `clearerr`
- `fileno`

## Formatted output

- `printf`(`const char *fmt, ...`)
- `fprintf`(`FILE *fp, const char *fmt, ...`)
- `sprintf`(`char *str, const char *fmt, ...`)
- `_errmsg`(`int nerr, const char *msg, ...`)

### Notes

- Long integer formatting is supported in the current library.
- Floating-point formatting is available through the float-enabled library variant.

## Line and block I/O

- `gets`(`char *str`)
- `fgets`(`char *str, int size, FILE *stream`)
- `fread`(`void *ptr, size_t size, size_t nmemb, FILE *stream`)
- `fwrite`(`const void *ptr, size_t size, size_t nmemb, FILE *stream`)

## Stream opening and closing

- `fopen`(`const char *path, const char *mode`)
- `fdopen`(`int filedes, const char *mode`)
- `freopen`(`const char *pathname, const char *mode, FILE *stream`)
- `popen`(`const char *command, const char *type`)
- `pclose`(`FILE *stream`)
- `fclose`(`FILE *fp`)
- `fflush`(`FILE *fp`)
- `setbuf`(`FILE *stream, char *buf`)

## Positioning

- `fseek`(`FILE *fp, long pos, int whence`)
- `ftell`(`FILE *fp`)
- `rewind`(`FILE *fp`)

Seek origins come from `unistd.h`:

- `SEEK_SET`
- `SEEK_CUR`
- `SEEK_END`
