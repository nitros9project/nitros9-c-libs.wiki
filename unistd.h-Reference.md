# unistd.h Reference

`unistd.h` provides process, path, file-descriptor, and memory-break interfaces.

## Standard file descriptors

- `STDIN_FILENO`
- `STDOUT_FILENO`
- `STDERR_FILENO`

## Access mode constants

- `F_OK`
- `X_OK`
- `W_OK`
- `R_OK`

## Seek constants

- `SEEK_SET`
- `SEEK_CUR`
- `SEEK_END`

## Process control

- `exit(int status)`
- `_exit(int status)`
- `getpid(void)`
- `pause(void)`
- `sync(void)`

## File creation and opening

- `creat(const char *pathname, int mode)`
- `create(const char *pathname, int mode, int perm)`
- `open(const char *pathname, int mode)`
- `close(int fd)`
- `dup(int fd)`

## File I/O

- `read(int filedes, char *data, int count)`
- `readln(int filedes, char *data, int count)`
- `write(int filedes, char *data, int count)`
- `writeln(int filedes, char *data, int count)`

## File/path operations

- `access(const char *pathname, int mode)`
- `chmod(const char *pathname, int mode)`
- `chown(const char *pathname, int owner)`
- `chdir(const char *pathname)`
- `chxdir(const char *pathname)`
- `mknod(const char *pathname, int mode)`
- `unlink(const char *pathname)`
- `unlinkx(const char *pathname, int mode)`

## Positioning and device queries

- `lseek(int fildes, off_t offset, int origin)`
- `isatty(int fd)`
- `devtyp(int fd)`

## Error and timing helpers

- `prerr(int filenum, int errcode)`
- `tsleep(clock_t ticks)`

## Program memory layout helpers

The header exposes runtime globals describing the OS-9 program memory layout:

- `_mtop`
- `_sttop`
- `_stbot`
- `_memend`

## Break management

- `sbrk(int increase)`
- `brk(void *ptr)`
- `ibrk(int increase)`
- `unbrk(int decrease)`

These provide both traditional heap growth and access to the initial OS-9 allocation region.
