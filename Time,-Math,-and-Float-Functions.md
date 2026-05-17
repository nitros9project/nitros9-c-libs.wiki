# Time, Math, and Float Functions

This section covers time conversion, float-runtime helpers, and math support.

## Time and date functions

From `time.h`:

- [`_os_getime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L42)(`_os_time *time`)
- [`_os_setime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L43)(`_os_time *time`)
- [`time`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L45)(`time_t *arg`)
- [`o2utime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L46)(`_os_time *tp`)
- [`u2otime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L47)(`_os_time *otime, struct tm *tmp`)
- [`localtime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L48)(`const time_t *ticks`)
- [`gmtime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L49)(`const time_t *ticks`)
- [`asctime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L50)(`const struct tm *tmp`)
- [`ctime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L51)(`const time_t *ticks`)
- [`mktime`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/time.h#L52)(`struct tm *tp`)

Important types:

- `time_t`
- `_os_time`
- `struct tm`

## Float runtime support

The float-enabled library variant `libcf.a` includes:

- float formatting support for `printf` and `sprintf`
- [`atof`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdlib.h#L10)
- [`frexp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L9)
- [`ldexp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L9)

Use `libcf.a` when the program needs `%f`, `%e`, `%g`, `atof`, `frexp`, `ldexp`, or other float runtime services.

## Math functions

The math surface depends on the active CMOC float model.

Representative functions include:

- [`sin`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L5), [`cos`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L5), [`tan`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L5)
- [`asin`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L5), [`acos`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L5), [`atan`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L5)
- [`sinh`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6), [`cosh`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6), [`tanh`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6)
- [`asinh`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6), [`acosh`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6), [`atanh`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6)
- [`pow`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L6)
- [`exp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L7), [`antilg`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L7)
- [`log`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L7), [`log10`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L7)
- [`sqrt`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L8), [`sqr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L8), [`inv`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L8)
- [`trunc`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L8)
- [`frexp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L9), [`ldexp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L9)
- [`dexp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L10), [`dabs`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L10)

Angle-conversion helpers:

- [`rad`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L19)(`int degrees`)
- [`deg`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/math.h#L19)(`int radians`)

## Numeric conversion helpers

Related conversion routines live in `stdlib.h`:

- [`atoi`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdlib.h#L12)
- [`atol`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdlib.h#L13)
- [`htoi`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdlib.h#L19)
- [`htol`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdlib.h#L20)
- [`atof`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/stdlib.h#L10) when float support is enabled
