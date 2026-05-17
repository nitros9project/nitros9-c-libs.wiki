# Signal and Process Functions

This section covers process exit, process IDs, signal handling, and related low-level helpers.

## Process lifecycle

From `unistd.h`:

- [`exit`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L27)(`int status`)
- [`_exit`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L28)(`int status`)
- [`getpid`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/unistd.h#L29)(`void`)

## Signals

From `signal.h`:

- [`signal`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/signal.h#L14)(`int interrupt, sighandler_t address`)
- [`intercept`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/signal.h#L15)(`sighandler_t func`)
- [`kill`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/include/signal.h#L16)(`int tid, int interrupt`)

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
