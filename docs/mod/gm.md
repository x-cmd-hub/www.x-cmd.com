---
url: /mod/gm.md
---
# x gm

GraphicsMagick is a powerful image processing tool, similar to ImageMagick.

This module is mainly designed to help users quickly install and use graphicsmagick using pixi in an environment without graphicsmagick.

For information about pixi, please visit https://prefix.dev/ or run 'x pixi --help'.

## Examples

Convert jpg image into a png format

```sh
x gm convert test.jpg test.png
```

Resize an image with a new width

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

View the supported formats for convert image

```sh
x gm convert -list formats
```

Equivalent to the `gm -help` command

```sh
x gm -- -help
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gm --](/mod/gm/--.md) | Run the 'gm' command directly |
