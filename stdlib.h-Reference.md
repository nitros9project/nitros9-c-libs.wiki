# stdlib.h Reference

`stdlib.h` provides numeric conversion, allocation, search/sort, and utility routines.

## Random numbers

- `rand(void)`
- `srand(unsigned seed)`

## Numeric conversion

- `atoi(const char *str)`
- `atol(const char *str)`
- `htoi(const char *str)`
- `htol(const char *str)`

When float support is enabled:

- `atof(const char *str)`

## Number-to-string helpers

- `itoa(int value, char *buffer)`
- `ltoa(long value, char *buffer)`
- `utoa(unsigned value, char *buffer)`
- `itoa10(int value, char *buffer)`
- `utoa10(unsigned value, char *buffer)`

## Min/max helpers

- `max(int a, int b)`
- `min(int a, int b)`
- `umin(unsigned a, unsigned b)`
- `umax(unsigned a, unsigned b)`

## Temporary files and command execution

- `mktemp(char *template)`
- `system(const char *command)`
- `abort(void)`

## 3-byte / long compatibility helpers

These preserve older compatibility entry points:

- `l3tol(long *lp, const char *cp, int n)`
- `ltol3(char *cp, const long *lp, int n)`
- `c3tol(long *lp, const char *cp)`
- `ltoc3(char *cp, long value)`

## Memory allocation

- `calloc(size_t count, size_t size)`
- `free(void *ptr)`
- `malloc(size_t size)`
- `realloc(void *ptr, size_t size)`

## Search and sort

- `bsearch(const void *key, const void *base, size_t nmemb, size_t size, int (*compar)(const void *, const void *))`
- `qsort(void *base, size_t nmemb, size_t size, int (*compar)(const void *, const void *))`

## Library variants

`stdlib.h` is shared by both:

- `libc.a`
- `libcf.a`

If the program needs float parsing through `atof`, it should link against `libcf.a`.
