# Library Reference

This page is the top-level index for the CMOC OS-9 C Library reference manual.

## Core function groups

- [[String and Memory Functions]]
- [[Stdio Functions]]
- [[OS-9 System Calls]]
- [[Time, Math, and Float Functions]]
- [[Signal and Process Functions]]
- [[CGFX Functions]]

## Library variants

- `libc.a`: base library for non-float programs
- `libcf.a`: float-enabled library for `%f`, `%e`, `%g`, `atof`, `frexp`, `ldexp`, and related float runtime support
- `libcgfx.a`: graphics, windowing, and CGFX UI support

## Source of truth

Declarations still live in the project headers under:

- `include/`
- `cgfx/include/`

The wiki reference is intended to track that live surface in a human-readable form.
