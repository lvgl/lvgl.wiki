## Overview

The Line Meter object consists some **radial lines** which draw a scale. When setting a new value with `lv_lmeter_set_value(lmeter, new_value)` the proportional part of the scale will be recolored. 

The `lv_lmeter_set_range(lmeter, min, max)` function sets the **range** of the line meter.

You can set the **angle** of the scale and the **number of the lines** by: `lv_lmeter_set_scale(lmeter, angle, line_num)`. The default angle is 240 and the default line number is 31

## Style usage

The line meter uses one style which can be set by `lv_lmeter_set_style(lmeter, &style)`. The line meter's properties are derived from the following style attributes:

- **line.color** "inactive line's" color which are greater then the current value
- **body.main_color** "active line's" color at the beginning of the scale
- **body.grad_color** "active line's" color at the end of the scale (gradient with main color)
- **body.padding.hor** line length
- **line.width** line width

The default style is _lv_style_pretty_color_.

## Notes

- The line meter has no background.
- It is recommended to use **antialiasing** on smaller dpi displays to show smooth lines
- Odd number of scale lines look better
- It looks better if scale angle is: (line number - 1) * N, where N is an integer

## Example

![Line meter image](https://raw.githubusercontent.com/wiki/littlevgl/lvgl/img/line-meter-lv_lmeter.png)