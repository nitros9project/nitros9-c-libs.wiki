# string.h Reference

`string.h` provides byte-oriented memory routines and string helpers, including several compatibility functions not found in a minimal ANSI C surface.

## Concatenation and copy

- `strcat(char *dst, const char *src)`
- `strncat(char *dst, const char *src, size_t n)`
- `strcpy(char *dst, const char *src)`
- `strncpy(char *dst, const char *src, size_t len)`
- `strhcpy(char *dst, const char *src)`
- `strclr(char *str, int cnt)`
- `strucat(char *dst, const char *src)`
- `strucpy(char *dst, const char *src)`

## Search and navigation

- `index(char *str, int c)`
- `rindex(char *str, int c)`
- `strchr(char *str, int c)`
- `strrchr(char *str, int c)`
- `strend(const char *str)`
- `strpbrk(const char *s1, const char *s2)`
- `findstr(const char *haystack, const char *needle)`
- `findnstr(const char *haystack, const char *needle, int limit)`

## Comparison

- `strcmp(const char *s1, const char *s2)`
- `strncmp(const char *s1, const char *s2, size_t len)`
- `strucmp(const char *s1, const char *s2)`
- `strnucmp(const char *s1, const char *s2, size_t len)`
- `patmatch(const char *pattern, const char *str, char forceCase)`

## Length and tokenization

- `strlen(const char *s)`
- `strspn(const char *s1, const char *s2)`
- `strcspn(const char *s1, const char *s2)`
- `strtok(char *str, char *step)`

## Byte and memory routines

- `memcpy(void *dst, void *src, size_t len)`
- `memccpy(char *dst, const char *src, int c, int n)`
- `memset(void *dst, int c, size_t len)`
- `memchr(void *data, int c, size_t len)`
- `memcmp(const char *dst, const char *src, size_t len)`
- `memncmp(const char *dst, const char *src, size_t len)`
- `swab(int value)`

## Miscellaneous helpers

- `reverse(char *str)`
- `pwcryp(char *str)`
- `_strass(char *to, char *from, int count)`

## H-string support

- `strtohstr(char *dst, const char *src)`
- `hstrtostr(char *dst, char *src)`
- `hputs(const char *)`

## Notes

The library includes both standard interfaces and compatibility-oriented helpers carried forward from earlier OS-9 and KLibc environments. For portable code, prefer the standard forms where practical.
