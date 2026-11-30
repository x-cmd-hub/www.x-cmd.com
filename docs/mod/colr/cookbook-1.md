---
url: /mod/colr/cookbook-1.md
---


# x colr: Your Terminal Color Assistant

`x colr` is a powerful command-line tool for easily finding and using colors in the terminal. It supports multiple color systems including 8-color, 256-color, and RGB, and provides various features to help you find the right colors and display them in different ways.

## Quick Start

Using `x colr` is very simple. The most basic usage is to run `x colr` directly, which lists all colors in the 256-color palette with their codes and approximate colors.

```bash
x colr
```

Want to view the 8-color palette? Just run:

```bash
x colr 8
```

## Find Similar Colors

The power of `x colr` lies in its ability to find similar colors based on color names or codes you provide. For example, to find colors similar to green:

```bash
x colr ls green
```

You can also use RGB color codes:

```bash
x colr rgb(0, 128, 0)  # Or use hex #008000
```

Or, directly input hex color codes:

```bash
x colr #008000
```


## Advanced Usage: Rainbow Effects and Custom Ranges

`x colr` also supports generating rainbow-colored output and allows you to customize color ranges and steps:

```bash
x colr rainbow --min 100 --max 200 --step 50
```

This generates a rainbow output with minimum RGB value 100, maximum RGB value 200, and step size 50. You can adjust the `--min`, `--max`, and `--step` parameters as needed. The `--color` parameter can specify using true color or 256-color. The `--norand` parameter can disable random color generation.


## Preset Color Schemes

`x colr` provides some preset color schemes, such as:

::::ul
::: li **`--blue`**: Display approximate colors for blue, cyan, and turquoise
:::
::: li **`--pink`**: Display approximate colors for purple, pink, and magenta
:::
::: li **`--purple`**: Display approximate colors for blue, purple, and magenta
:::
::: li **`--red`**: Display approximate colors for red, maroon, and pink
:::
::: li **`--yellow`**: Display approximate colors for yellow and orange
:::
::: li **`--green`**: Display approximate colors for green, teal, olive, and lime
:::
::: li **`--gray`**: Display approximate colors for gray
:::
::: li **`--black`**: Display approximate colors for gray and black
:::
::: li **`--white`**: Display approximate colors for gray and white
:::
::::


For example, to view approximate colors for red:

```bash
x colr --red
```


## Summary

`x colr` is a powerful color tool that helps you easily handle colors in the terminal. Whether finding similar colors, generating rainbow effects, or using preset color schemes, `x colr` meets your needs and makes your terminal more colorful. Try it out, you'll find it very useful in shell scripts and terminal applications.
