# OS-9 System Calls

This section covers the low-level and Unix-style file and path interfaces exposed primarily through `unistd.h`, along with the project’s explicit OS-9 wrapper model.

## Standard file descriptors

- `STDIN_FILENO`
- `STDOUT_FILENO`
- `STDERR_FILENO`

## File creation and opening

- [`creat`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L32)(`const char *pathname, int mode`)
- [`create`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L33)(`const char *pathname, int mode, int perm`)
- [`open`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L34)(`const char *pathname, int mode`)
- [`close`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L39)(`int fd`)
- [`dup`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L40)(`int fd`)

## File I/O

- [`read`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L35)(`int filedes, char *data, int count`)
- [`readln`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L36)(`int filedes, char *data, int count`)
- [`write`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L37)(`int filedes, char *data, int count`)
- [`writeln`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L38)(`int filedes, char *data, int count`)

## Path and attribute operations

- [`access`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L41)(`const char *pathname, int mode`)
- [`chmod`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L42)(`const char *pathname, int mode`)
- [`chown`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L43)(`const char *pathname, int owner`)
- [`chdir`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L44)(`const char *pathname`)
- [`chxdir`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L45)(`const char *pathname`)
- [`mknod`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L50)(`const char *pathname, int mode`)
- [`unlink`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L51)(`const char *pathname`)
- [`unlinkx`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L52)(`const char *pathname, int mode`)

Access-mode constants:

- `F_OK`
- `X_OK`
- `W_OK`
- `R_OK`

## Positioning and device queries

- [`lseek`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L53)(`int fildes, off_t offset, int origin`)
- [`isatty`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L54)(`int fd`)
- [`devtyp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L55)(`int fd`)

Seek constants:

- `SEEK_SET`
- `SEEK_CUR`
- `SEEK_END`

## Sleep and error helpers

- [`pause`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L46)(`void`)
- [`sync`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L47)(`void`)
- [`prerr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L48)(`int filenum, int errcode`)
- [`tsleep`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L49)(`clock_t ticks`)

## Explicit OS-9 wrapper model

The library also supports an explicit wrapper style where:

- the return value is reserved for the error code
- result values are passed by reference

Typical examples include `_os_open`, `_os_read`, and `_os_write`.

This model is useful when the caller wants consistent low-level error handling without depending on `errno`.

## Break and heap control

Runtime globals describing the OS-9 process memory layout:

- `_mtop`
- `_sttop`
- `_stbot`
- `_memend`

Break-management helpers:

- [`sbrk`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L95)(`int increase`)
- [`brk`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L96)(`void *ptr`)
- [`ibrk`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L101)(`int increase`)
- [`unbrk`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L102)(`int decrease`)
