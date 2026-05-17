# Signal and Process Functions

This section covers process exit, process IDs, signal handling, and related low-level helpers.

Current declarations: [`include/unistd.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/unistd.h) and [`include/signal.h`](https://github.com/nitros9project/cmoc_os9/blob/master/include/signal.h)

## Process lifecycle

From `unistd.h`:

- `exit`(`int status`)
- `_exit`(`int status`)
- `getpid`(`void`)

## Signals

From `signal.h`:

- `signal`(`int interrupt, sighandler_t address`)
- `intercept`(`sighandler_t func`)
- `kill`(`int tid, int interrupt`)

Signal constants:

- `SIGKILL`
- `SIGWAKE`
- `SIGQUIT`
- `SIGINT`

Handler constants:

- `SIG_DFL`
- `SIG_IGN`

Handler type:

- `sighandler_t`

## Notes

- `signal()` installs a handler for a specific signal number.
- `intercept()` installs the process intercept handler.
- `kill()` sends a signal to the target task or process ID.

The current library also includes dedicated regression tests for the signal and intercept paths.
