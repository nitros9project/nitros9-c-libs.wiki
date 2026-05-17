# CGFX Functions

This section is the top-level reference entry for the CGFX library.

Current declarations: [`cgfx/include/cgfx.h`](https://github.com/nitros9project/cmoc_os9/blob/master/cgfx/include/cgfx.h), [`cgfx/include/menu.h`](https://github.com/nitros9project/cmoc_os9/blob/master/cgfx/include/menu.h), [`cgfx/include/dialog.h`](https://github.com/nitros9project/cmoc_os9/blob/master/cgfx/include/dialog.h), and related headers under [`cgfx/include/`](https://github.com/nitros9project/cmoc_os9/tree/master/cgfx/include)

CGFX is the CoCo 3 windowing and graphics support layer used by this project.

The CGFX surface is broad. The most useful way to read it is by subsystem.

## Utility and setup

- `movemem`(`void *dest, const void *src, int bytes`)
- `SetType`(`path_id path, int stype, int fg, int bg`)

## Text and window control

Representative text/window calls include:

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

## Input and pointers

- `MouseKey`(`path_id path`)

The library also defines pointer-buffer identifiers such as:

- `PTR_ARR`
- `PTR_PEN`
- `PTR_LCH`
- `PTR_SLP`
- `PTR_ILL`
- `PTR_TXT`
- `PTR_SCH`

## Buttons and radio buttons

- `BUp`
- `BDown`
- `RBUp`
- `RBDown`

## Menus and dialogs

From the CGFX UI headers:

- `Menu`
- `MenuXY`
- `MVMenu`
- `MVMenuXY`
- `Dialog`
- `getstr`

Important types:

- `ITEM`
- `DIALOG`

## Object support

- `AddObj`
- `MoveObj`
- `DelObj`

Important type:

- `OBJECT`

## Polygon and transform helpers

The CGFX library includes polygon and transform support such as:

- polyline helpers
- polygon fill helpers
- polygon transform helpers
- sine/cosine helpers used by the polygon code

## Alarm support

- `_cgfx_alarm_set`(`void *time_buffer`)
- `_cgfx_alarm_get`(`void *time_buffer`)
- `_cgfx_alarm_clear`(`void`)
- `_cgfx_alarm_signal`(`void *time_buffer, int signo`)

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
