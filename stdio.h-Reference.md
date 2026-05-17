# stdio.h Reference

`stdio.h` defines the buffered I/O surface for the CMOC OS-9 C Library.

## Types

### `FILE`

The library uses a classic `_iobuf` structure:

- `_ptr`: current buffer pointer
- `_base`: buffer base
- `_end`: buffer end
- `_flag`: status and mode bits
- `_fd`: OS-9 path number
- `_save`: single-character save area for unbuffered `ungetc`
- `_bufsiz`: buffer size

### Standard streams

- `stdin`
- `stdout`
- `stderr`

These are backed by `_iob[_NFILE]`.

## Constants and flags

- `BUFSIZ`
- `_NFILE`
- `EOF`
- `EOL`
- `PMODE`

Internal `FILE` flags include:

- `_READ`
- `_WRITE`
- `_UNBUF`
- `_BIGBUF`
- `_EOF`
- `_ERR`
- `_SCF`
- `_RBF`
- `_WRITTEN`
- `_INIT`

## Character and word I/O

- `getc(FILE *stream)`
- `ungetc(int c, FILE *stream)`
- `getw(FILE *stream)`
- `putc(int c, FILE *stream)`
- `putw(int w, FILE *stream)`
- `puts(const char *s)`
- `fputs(const char *s, FILE *stream)`

Related macros:

- `fgetc`
- `putchar`
- `getchar`
- `ferror`
- `feof`
- `clearerr`
- `fileno`

## Formatted I/O

- `printf(const char *fmt, ...)`
- `fprintf(FILE *fp, const char *fmt, ...)`
- `sprintf(char *str, const char *fmt, ...)`
- `_errmsg(int nerr, const char *msg, ...)`

Long integer formatting is supported in the current library. Floating-point formatting is available through the float-enabled library variant.

## Line and block I/O

- `gets(char *str)`
- `fgets(char *str, int size, FILE *stream)`
- `fread(void *ptr, size_t size, size_t nmemb, FILE *stream)`
- `fwrite(const void *ptr, size_t size, size_t nmemb, FILE *stream)`

## Stream opening and closing

- `fopen(const char *path, const char *mode)`
- `fdopen(int filedes, const char *mode)`
- `freopen(const char *pathname, const char *mode, FILE *stream)`
- `popen(const char *command, const char *type)`
- `pclose(FILE *stream)`
- `fclose(FILE *fp)`
- `fflush(FILE *fp)`
- `setbuf(FILE *stream, char *buf)`

## Positioning

- `fseek(FILE *fp, long pos, int whence)`
- `ftell(FILE *fp)`
- `rewind(FILE *fp)`

The usual seek origins are provided by `unistd.h`:

- `SEEK_SET`
- `SEEK_CUR`
- `SEEK_END`
