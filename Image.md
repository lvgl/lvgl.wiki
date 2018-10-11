## Overview

The Images are the basic object to **display images**. To provide maximum flexibility the **source of the image** can be:

- a variable in the code (a C array with the pixels)
- a file stored externally (like on an SD card)
- a text with [Symbols](https://littlevgl.com/basics#symbol-fonts)

To set the source of an image the `lv_img_set_src` function can be used. 

To generate a pixel array **from a PNG, JPG or BMP** image use the [Online image converter tool](https://littlevgl.com/image-to-c-array) and set the converted image with its pointer: 

```
lv_img_set_src(img1, &converted_img_var);
```

To use **external files** you also need to convert the image files using the online converter tool but now you should select the binary Output format.  To see how to handle external image files from LittlevGL check the [Tutorial](https://github.com/littlevgl/lv_examples/tree/master/lv_tutorial/6_images).  

You can set a **symbol**  from lv_symbol_def.h too. In this case, the image will be rendered as text according to the **font** specified in the style.  It enables to use light weighted mono-color 
"letters" instead of real images. You can set symbol like this: 

```
lv_img_set_src(img1, SYMBOL_OK);
```

The internal (variable) and external images support 2 **transparency handling** methods:

- **Chrome keying** `LV_COLOR_TRANSP` (lv_conf.h) will be transparent
- **Alpha byte** Add an alpha byte to every pixel

These options can be selected in the online font converter.

The images can be **re-colored in run-time** to any color according to the brightness of the pixels. It is very useful to show different states (selected, inactive, pressed etc) of an image without storing more versions of the same image. This feature can be enabled in the style by setting `img.intense` between `LV_OPA_TRANSP` (no recolor, value: 0) and `LV_OPA_COVER` (full recolor, value: 255). The default value is `LV_OPA_TRANSP` so this feature is disabled.

It is possible to **automatically set the size** of the image object to the image source's width and height if enabled by the `lv_img_set_auto_size(image, true)` function. If _auto size_ is enabled then when a new file is set the object size is automatically changed. Later you can modify the size manually. If the object size is 
greater then the image size in any directions then the image will be repeated like a mosaic.  The auto size is enabled by default if the image is not a screen.

The images' default style is NULL so they **inherit the parent's style**.

## Style usage

- For images **style.img**
- For symbols **style.text**

## Notes

- Symbols names (like SYMBOL_EDIT) are short strings, therefore, you can concatenate them to show more symbols.