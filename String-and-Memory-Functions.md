# String and Memory Functions

This section covers the byte, string, tokenization, and compatibility helpers exposed through `string.h`.

Current declarations: [`include/string.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/string.h)

## Concatenation and copy

- `strcat`: append a null-terminated string.
- `strncat`: append at most `n` characters.
- `strcpy`: copy a null-terminated string.
- `strncpy`: copy up to `len` characters.
- `strhcpy`: helper for hstring-style copies.
- `strclr`: clear `cnt` characters in place.
- `strucat`: uppercase-aware concatenation helper.
- `strucpy`: uppercase-aware copy helper.

## Search and navigation

- `index`: first occurrence of `c`.
- `rindex`: last occurrence of `c`.
- `strchr`: standard first-occurrence search.
- `strrchr`: standard last-occurrence search.
- `strend`: return a pointer to the terminating null.
- `strpbrk`: first byte in `s1` that matches any byte in `s2`.
- `findstr`: substring search.
- `findnstr`: bounded substring search.

## Comparison

- `strcmp`: lexical compare.
- `strncmp`: bounded lexical compare.
- `strucmp`: case-insensitive compare.
- `strnucmp`: bounded case-insensitive compare.
- `patmatch`: wildcard/pattern match helper.

## Length and tokenization

- `strlen`: string length.
- `strspn`: initial span of accepted characters.
- `strcspn`: initial span of rejected characters.
- `strtok`: tokenization helper.

## Memory and byte functions

- `memcpy`: copy `len` bytes.
- `memccpy`: copy until byte `c` or `n` bytes.
- `memset`: fill memory with byte `c`.
- `memchr`: find byte `c`.
- `memcmp`: compare `len` bytes.
- `memncmp`: variant used by legacy callers.
- `swab`: byte-swap helper for 16-bit values.

## Miscellaneous helpers

- `reverse`: reverse a string in place.
- `pwcryp`: password-crypt helper.
- `_strass`: low-level assignment helper.

## H-string helpers

- `strtohstr`
- `hstrtostr`
- `hputs`

These are compatibility-oriented helpers and are less portable than the standard string routines.
