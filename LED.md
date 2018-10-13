## Overview

The LEDs are rectangle-like (or circle) object. You can set their **brightness** with `lv_led_set_bright(led, bright)`. The brightness should be between 0 (darkest) and 255 (lightest).

Use `lv_led_on(led)` and `lv_led_off(led)` to set the brightness to a predefined  ON or OFF value.  The `lv_led_toggle(led)` toggles between the ON and OFF state.

## Style usage

The LED uses one style which can be set by `lv_led_set_style(led, &style)`. To determine the appearance the **style.body** properties are used. The colors are darkened and shadow width is reduced at lower brightness  and gains its original value at brightness 255 to show a lighting effect.  The default style is: `lv_style_pretty_color`.

## Notes

- Typically the default style is not suitable therefore you have to create you own style. See the Examples.