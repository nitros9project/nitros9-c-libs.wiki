# Library Reference

This page is the index for the CMOC OS-9 C Library reference material.

The library surface is split across the base C runtime, the OS-9 wrapper layer, time and process support, and CGFX.

## Core C library headers

- `assert.h`
- `ctype.h`
- `fcntl.h`
- `math.h`
- `setjmp.h`
- `signal.h`
- `stdio.h`
- `stdlib.h`
- `string.h`
- `strings.h`
- `time.h`
- `unistd.h`
- `utime.h`

## OS-9 and system headers

- `dir.h`
- `memory.h`
- `module.h`
- `os.h`
- `password.h`
- `sets.h`
- `sys/types.h`

## Project-specific or support headers

- `arg.h`
- `dbg.h`
- `debug.h`
- `local.h`
- `mat.h`

## CGFX headers

- `cgfx.h`
- `dialog.h`
- `keysense.h`
- `menu.h`
- `mouse.h`
- `object.h`
- `polygon.h`
- `stdmenu.h`
- `wind.h`
- `buffs.h`

## Recommended reference structure

If the reference grows into per-header pages, the first useful split is:

- [[stdio.h Reference]]
- [[stdlib.h Reference]]
- [[string.h Reference]]
- [[unistd.h Reference]]
- `signal.h Reference`
- `time.h Reference`
- `math.h Reference`
- [[cgfx.h Reference]]

That grouping reflects the parts most likely to be used directly by downstream programs.

## Notes on library variants

- `libc.a` is the base library for non-float programs.
- `libcf.a` is the float-enabled library and should be used when the program needs `%f`, `%e`, `%g`, `atof`, `frexp`, `ldexp`, or other float runtime support.
- `libcgfx.a` provides the CGFX surface.

## Current reference status

This page is currently an index rather than a full symbol-by-symbol manual.

The source of truth for declarations is still the header set under:

- `include/`
- `cgfx/include/`

The next logical step is to expand this index into per-header pages, starting with `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`, and `cgfx.h`.
