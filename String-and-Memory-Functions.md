# String and Memory Functions

This section covers the byte, string, tokenization, and compatibility helpers exposed through `string.h`.

## Concatenation and copy

- [`strcat`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L6): append a null-terminated string.
- [`strncat`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L7): append at most `n` characters.
- [`strcpy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L9): copy a null-terminated string.
- [`strncpy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L10): copy up to `len` characters.
- [`strhcpy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L8): helper for hstring-style copies.
- [`strclr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L11): clear `cnt` characters in place.
- [`strucat`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L12): uppercase-aware concatenation helper.
- [`strucpy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L13): uppercase-aware copy helper.

## Search and navigation

- [`index`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L14): first occurrence of `c`.
- [`rindex`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L15): last occurrence of `c`.
- [`strchr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L25): standard first-occurrence search.
- [`strrchr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L26): standard last-occurrence search.
- [`strend`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L18): return a pointer to the terminating null.
- [`strpbrk`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L30): first byte in `s1` that matches any byte in `s2`.
- [`findstr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L31): substring search.
- [`findnstr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L32): bounded substring search.

## Comparison

- [`strcmp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L19): lexical compare.
- [`strncmp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L20): bounded lexical compare.
- [`strucmp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L22): case-insensitive compare.
- [`strnucmp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L23): bounded case-insensitive compare.
- [`patmatch`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L24): wildcard/pattern match helper.

## Length and tokenization

- [`strlen`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L21): string length.
- [`strspn`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L27): initial span of accepted characters.
- [`strcspn`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L28): initial span of rejected characters.
- [`strtok`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L29): tokenization helper.

## Memory and byte functions

- [`memcpy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L36): copy `len` bytes.
- [`memccpy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L37): copy until byte `c` or `n` bytes.
- [`memset`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L38): fill memory with byte `c`.
- [`memchr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L39): find byte `c`.
- [`memcmp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L40): compare `len` bytes.
- [`memncmp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L41): variant used by legacy callers.
- [`swab`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L42): byte-swap helper for 16-bit values.

## Miscellaneous helpers

- [`reverse`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L16): reverse a string in place.
- [`pwcryp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L17): password-crypt helper.
- [`_strass`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L34): low-level assignment helper.

## H-string helpers

- [`strtohstr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L45)
- [`hstrtostr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L47)
- [`hputs`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/string.h#L49)

These are compatibility-oriented helpers and are less portable than the standard string routines.
