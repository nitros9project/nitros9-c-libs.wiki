# CGFX Functions

This section is the top-level reference entry for the CGFX library.

CGFX is the CoCo 3 windowing and graphics support layer used by this project.

The CGFX surface is broad. The most useful way to read it is by subsystem.

## Utility and setup

- [`movemem`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L10)(`void *dest, const void *src, int bytes`)
- [`SetType`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L20)(`path_id path, int stype, int fg, int bg`)

## Text and window control

Representative text/window calls include:

- [`_cgfx_curhome`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L116)
- [`_cgfx_curon`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L124)
- [`_cgfx_curoff`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L132)
- [`_cgfx_curlft`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L140)
- [`_cgfx_currght`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L148)
- [`_cgfx_curup`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L156)
- [`_cgfx_curdwn`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L164)
- [`_cgfx_erline`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L172)
- [`_cgfx_ereoline`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L180)
- [`_cgfx_ereoscrn`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L188)
- [`_cgfx_clear`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L196)
- [`_cgfx_bell`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L204)
- [`_cgfx_crrtn`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L212)
- [`_cgfx_revon`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L220)
- [`_cgfx_revoff`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L228)
- [`_cgfx_undlnon`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L236)
- [`_cgfx_undlnoff`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L244)
- [`_cgfx_blnkon`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L254)
- [`_cgfx_blnkoff`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L264)
- [`_cgfx_insline`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L274)
- [`_cgfx_delline`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L284)
- [`_cgfx_curxy`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L295)

## Input and pointers

- [`MouseKey`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L74)(`path_id path`)

The library also defines pointer-buffer identifiers such as:

- `PTR_ARR`
- `PTR_PEN`
- `PTR_LCH`
- `PTR_SLP`
- `PTR_ILL`
- `PTR_TXT`
- `PTR_SCH`

## Buttons and radio buttons

- [`BUp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L32)
- [`BDown`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L42)
- [`RBUp`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L53)
- [`RBDown`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L64)

## Menus and dialogs

From the CGFX UI headers:

- [`Menu`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/menu.h#L13)
- [`MenuXY`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/menu.h#L14)
- [`MVMenu`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/menu.h#L15)
- [`MVMenuXY`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/menu.h#L16)
- [`Dialog`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/dialog.h#L26)
- [`getstr`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/dialog.h#L27)

Important types:

- `ITEM`
- `DIALOG`

## Object support

- [`AddObj`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/object.h#L23)
- [`MoveObj`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/object.h#L24)
- [`DelObj`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/object.h#L25)

Important type:

- `OBJECT`

## Polygon and transform helpers

The CGFX library includes polygon and transform support such as:

- polyline helpers
- polygon fill helpers
- polygon transform helpers
- sine/cosine helpers used by the polygon code

## Alarm support

- [`_cgfx_alarm_set`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L82)(`void *time_buffer`)
- [`_cgfx_alarm_get`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L90)(`void *time_buffer`)
- [`_cgfx_alarm_clear`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L97)(`void`)
- [`_cgfx_alarm_signal`](https://github.com/nitros9project/cmoc_os9/blob/codex/fix-write-and-float-build/cgfx/include/cgfx.h#L106)(`void *time_buffer, int signo`)

## Buffer groups

Common buffer-group constants include:

- `GRP_FONT`
- `GRP_CLIP`
- `GRP_PTR`
- `GRP_PAT2`
- `GRP_PAT4`
- `GRP_PAT6`

## Related headers

The CGFX public surface is split across:

- `cgfx.h`
- `menu.h`
- `dialog.h`
- `object.h`
- `mouse.h`
- `keysense.h`
- `polygon.h`
- `wind.h`
