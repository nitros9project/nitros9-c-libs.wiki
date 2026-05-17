# Time, Math, and Float Functions

This section covers time conversion, float-runtime helpers, and math support.

Current declarations: [`include/time.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/time.h), [`include/math.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/math.h), and [`include/stdlib.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/stdlib.h)

## Time and date functions

From `time.h`:

- `_os_getime`(`_os_time *time`)
- `_os_setime`(`_os_time *time`)
- `time`(`time_t *arg`)
- `o2utime`(`_os_time *tp`)
- `u2otime`(`_os_time *otime, struct tm *tmp`)
- `localtime`(`const time_t *ticks`)
- `gmtime`(`const time_t *ticks`)
- `asctime`(`const struct tm *tmp`)
- `ctime`(`const time_t *ticks`)
- `mktime`(`struct tm *tp`)

Important types:

- `time_t`
- `_os_time`
- `struct tm`

## Float runtime support

The float-enabled library variant `libcf.a` includes:

- float formatting support for `printf` and `sprintf`
- `atof`
- `frexp`
- `ldexp`

Use `libcf.a` when the program needs `%f`, `%e`, `%g`, `atof`, `frexp`, `ldexp`, or other float runtime services.

## Math functions

The math surface depends on the active CMOC float model.

Representative functions include:

- `sin`, `cos`, `tan`
- `asin`, `acos`, `atan`
- `sinh`, `cosh`, `tanh`
- `asinh`, `acosh`, `atanh`
- `pow`
- `exp`, `antilg`
- `log`, `log10`
- `sqrt`, `sqr`, `inv`
- `trunc`
- `frexp`, `ldexp`
- `dexp`, `dabs`

Angle-conversion helpers:

- `rad`(`int degrees`)
- `deg`(`int radians`)

## Numeric conversion helpers

Related conversion routines live in `stdlib.h`:

- `atoi`
- `atol`
- `htoi`
- `htol`
- `atof` when float support is enabled
