## Overview

The Text Area is **a page**  with a **label** and a **cursor** on it. You can **insert text or characters**  to the current cursor position with:

- `lv_ta_add_char(ta, 'c')`
- `lv_ta_add_text(ta, "insert this text")`

The `lv_ta_set_text(ta, "New text")` **changes the whole text**.

To **delete a character** from the left of the current cursor position use `lv_ta_del()`.

The cursor position can be modified directly like `lv_ta_set_cursor_pos(ta, 10)` or by stepping it:

- `lv_ta_cursor_right(ta)`
- `lv_ta_cursor_left(ta)`
- `lv_ta_cursor_up(ta)`
- `lv_ta_cursor_down(ta)`

There are several cursor types. You can set one of them with: `lv_ta_set_cursor_type(ta, LV_CURSOR_...)`

- LV_CURSOR_NONE
- LV_CURSOR_LINE
- LV_CURSOR_BLOCK
- LV_CURSOR_OUTLINE
- LV_CURSOR_UNDERLINE

You can 'OR' _LV_CURSOR_HIDDEN_ to any type to hide the cursor.

The Text area can be configures to be one lined with `lv_ta_set_one_line(ta, true)`.

The text area supports **password mode**. It can be enabled with `lv_ta_set_pwd_mode(ta, true)`.

## Style usage

Use `lv_ta_set_style(page, LV_TA_STYLE_...,  &style)` to set a new style for an element of the text area:

- **LV_TA_STYLE_BG** background's style which uses all _style.body_ properties. The label also uses this _style.label_ from this style.  (default: lv_style_pretty)
- **LV_TA_STYLE_SB** scrollbar's style which uses all _style.body_ properties (default: lv_style_transp)
- **LV_TA_STYLE_CURSOR** cursor style. If NULL then the library sets us a style automatically according to the label color and font

    - LV_CURSOR_LINE: a _style.line.width_ wide line but drawn as a rectangle as _style.body_. Hor. and ver. padding makes an offset on the cursor
    - LV_CURSOR_BLOCK: a rectangle as _style.body_  Hor. and ver. padding makes the rectangle larger
    - LV_CURSOR_OUTLINE: an empty rectangle (just a border) as _style.body_  Hor. and ver. padding makes the rectangle larger
    - LV_CURSOR_UNDERLINE: a _style.line.width_ wide line but drawn as a rectangle as _style.body_. Hor. and ver. padding makes an offset on the cursor 

## Notes

- In password mode `lv_ta_get_text(ta)` gives the real text and not the asterisk characters

## Example
![Text area image](https://raw.githubusercontent.com/wiki/littlevgl/lvgl/img/text-area-lv_ta.png)