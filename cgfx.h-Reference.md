# cgfx.h Reference

`cgfx.h` is the main public entry point for the CGFX library.

It exposes a mix of:

- text and window control
- graphics drawing
- buffer management
- input helpers
- UI widgets
- sound and alarm helpers

This page is intentionally high-level. The CGFX surface is large, and some areas are also split across related headers such as `menu.h`, `dialog.h`, `object.h`, `mouse.h`, and `polygon.h`.

## Utility helpers

- `movemem(void *dest, const void *src, int bytes)`
- `SetType(path_id path, int stype, int fg, int bg)`

## Button and radio helpers

- `BUp(...)`
- `BDown(...)`
- `RBUp(...)`
- `RBDown(...)`

These draw and update button-style widgets.

## Keyboard and mouse integration

- `MouseKey(path_id path)`

`MouseKey` merges keyboard and mouse-button events into a small polling helper interface.

## Alarm support

- `_cgfx_alarm_set(void *time_buffer)`
- `_cgfx_alarm_get(void *time_buffer)`
- `_cgfx_alarm_clear(void)`
- `_cgfx_alarm_signal(void *time_buffer, int signo)`

## Text/window control

Representative text control calls include:

- `_cgfx_curhome`
- `_cgfx_curon`
- `_cgfx_curoff`
- `_cgfx_curlft`
- `_cgfx_currght`
- `_cgfx_curup`
- `_cgfx_curdwn`
- `_cgfx_erline`
- `_cgfx_ereoline`
- `_cgfx_ereoscrn`
- `_cgfx_clear`
- `_cgfx_bell`
- `_cgfx_crrtn`
- `_cgfx_revon`
- `_cgfx_revoff`
- `_cgfx_undlnon`
- `_cgfx_undlnoff`
- `_cgfx_blnkon`
- `_cgfx_blnkoff`
- `_cgfx_insline`
- `_cgfx_delline`
- `_cgfx_curxy`

These operate on a window or device path and return an `error_code`.

## Buffer groups

The header defines standard buffer group numbers such as:

- `GRP_FONT`
- `GRP_CLIP`
- `GRP_PTR`
- `GRP_PAT2`
- `GRP_PAT4`
- `GRP_PAT6`

It also defines common font and pointer identifiers.

## Related headers

For the rest of the CGFX public surface, see:

- `menu.h`
- `dialog.h`
- `object.h`
- `mouse.h`
- `keysense.h`
- `polygon.h`
- `wind.h`

## Recommended next split

If the CGFX reference grows further, the cleanest follow-up pages are:

- `menu.h Reference`
- `dialog.h Reference`
- `object.h Reference`
- `polygon.h Reference`
- `mouse.h Reference`
