# String and Memory Functions

This section covers the byte, string, tokenization, and compatibility helpers exposed through `string.h`.

## Concatenation and copy

- `strcat(char *dst, const char *src)`: append a null-terminated string.
- `strncat(char *dst, const char *src, size_t n)`: append at most `n` characters.
- `strcpy(char *dst, const char *src)`: copy a null-terminated string.
- `strncpy(char *dst, const char *src, size_t len)`: copy up to `len` characters.
- `strhcpy(char *dst, const char *src)`: helper for hstring-style copies.
- `strclr(char *str, int cnt)`: clear `cnt` characters in place.
- `strucat(char *dst, const char *src)`: uppercase-aware concatenation helper.
- `strucpy(char *dst, const char *src)`: uppercase-aware copy helper.

## Search and navigation

- `index(char *str, int c)`: first occurrence of `c`.
- `rindex(char *str, int c)`: last occurrence of `c`.
- `strchr(char *str, int c)`: standard first-occurrence search.
- `strrchr(char *str, int c)`: standard last-occurrence search.
- `strend(const char *str)`: return a pointer to the terminating null.
- `strpbrk(const char *s1, const char *s2)`: first byte in `s1` that matches any byte in `s2`.
- `findstr(const char *haystack, const char *needle)`: substring search.
- `findnstr(const char *haystack, const char *needle, int limit)`: bounded substring search.

## Comparison

- `strcmp(const char *s1, const char *s2)`: lexical compare.
- `strncmp(const char *s1, const char *s2, size_t len)`: bounded lexical compare.
- `strucmp(const char *s1, const char *s2)`: case-insensitive compare.
- `strnucmp(const char *s1, const char *s2, size_t len)`: bounded case-insensitive compare.
- `patmatch(const char *pattern, const char *str, char forceCase)`: wildcard/pattern match helper.

## Length and tokenization

- `strlen(const char *s)`: string length.
- `strspn(const char *s1, const char *s2)`: initial span of accepted characters.
- `strcspn(const char *s1, const char *s2)`: initial span of rejected characters.
- `strtok(char *str, char *step)`: tokenization helper.

## Memory and byte functions

- `memcpy(void *dst, void *src, size_t len)`: copy `len` bytes.
- `memccpy(char *dst, const char *src, int c, int n)`: copy until byte `c` or `n` bytes.
- `memset(void *dst, int c, size_t len)`: fill memory with byte `c`.
- `memchr(void *data, int c, size_t len)`: find byte `c`.
- `memcmp(const char *dst, const char *src, size_t len)`: compare `len` bytes.
- `memncmp(const char *dst, const char *src, size_t len)`: variant used by legacy callers.
- `swab(int value)`: byte-swap helper for 16-bit values.

## Miscellaneous helpers

- `reverse(char *str)`: reverse a string in place.
- `pwcryp(char *str)`: password-crypt helper.
- `_strass(char *to, char *from, int count)`: low-level assignment helper.

## H-string helpers

- `strtohstr(char *dst, const char *src)`
- `hstrtostr(char *dst, char *src)`
- `hputs(const char *)`

These are compatibility-oriented helpers and are less portable than the standard string routines.
