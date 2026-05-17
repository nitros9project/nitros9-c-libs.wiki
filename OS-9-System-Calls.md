# OS-9 System Calls

This section covers the low-level and Unix-style file and path interfaces exposed primarily through `unistd.h`, along with the project’s explicit OS-9 wrapper model.

Current declarations: [`include/unistd.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/unistd.h)

## Standard file descriptors

- `STDIN_FILENO`
- `STDOUT_FILENO`
- `STDERR_FILENO`

## File creation and opening

- `creat`(`const char *pathname, int mode`)
- `create`(`const char *pathname, int mode, int perm`)
- `open`(`const char *pathname, int mode`)
- `close`(`int fd`)
- `dup`(`int fd`)

## File I/O

- `read`(`int filedes, char *data, int count`)
- `readln`(`int filedes, char *data, int count`)
- `write`(`int filedes, char *data, int count`)
- `writeln`(`int filedes, char *data, int count`)

## Path and attribute operations

- `access`(`const char *pathname, int mode`)
- `chmod`(`const char *pathname, int mode`)
- `chown`(`const char *pathname, int owner`)
- `chdir`(`const char *pathname`)
- `chxdir`(`const char *pathname`)
- `mknod`(`const char *pathname, int mode`)
- `unlink`(`const char *pathname`)
- `unlinkx`(`const char *pathname, int mode`)

Access-mode constants:

- `F_OK`
- `X_OK`
- `W_OK`
- `R_OK`

## Positioning and device queries

- `lseek`(`int fildes, off_t offset, int origin`)
- `isatty`(`int fd`)
- `devtyp`(`int fd`)

Seek constants:

- `SEEK_SET`
- `SEEK_CUR`
- `SEEK_END`

## Sleep and error helpers

- `pause`(`void`)
- `sync`(`void`)
- `prerr`(`int filenum, int errcode`)
- `tsleep`(`clock_t ticks`)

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

- `sbrk`(`int increase`)
- `brk`(`void *ptr`)
- `ibrk`(`int increase`)
- `unbrk`(`int decrease`)
