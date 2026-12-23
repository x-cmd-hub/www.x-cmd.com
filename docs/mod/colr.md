---
url: /mod/colr.md
---
# x colr

The Color Finder is a tool for finding ANSI colors and their corresponding color codes. It supports both 256-color and RGB color systems.

## Examples

List the code for all the colors in the 256-color palette and their corresponding approximate colors

```sh
x colr
```

A color-coded chart displaying 8-color

```sh
x colr 8
```

Find colors that are similar to green

```sh
x colr ls green
```

Display approximate colors for red

```sh
x colr --red
```

Find colors that are similar to rgb(0,128,0)

```sh
x colr 0,128,0
```

Find colors that are similar to #008000

```sh
x colr #008000
```

Output rainbow colors, with minimum RGB color value of 100, maximum RGB color value of 200, and color gamut interval of 50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x colr 8](/mod/colr/8.md) | A color-coded chart displaying 8-color |
| [x colr 256](/mod/colr/256.md) | A color code table displaying 256-color |
| [x colr fz](/mod/colr/fz.md) | List the code for all the colors in the 256-color palette and their corresponding approximate colors |
| [x colr ls](/mod/colr/ls.md) | Find colors that are similar to the specified 8color or 256color |
| [x colr rgb](/mod/colr/rgb.md) | Find colors that are similar to the specified RGB color |
| [x colr rainbow](/mod/colr/rainbow.md) | Rainbow-colored display output content |
