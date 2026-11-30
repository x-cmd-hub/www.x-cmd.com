---
url: /mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - Beautify Your Terminal

## Interactive Terminal Theme Preview

The `x theme` module can be used to modify command line prompt display styles and `x-cmd` interactive component color schemes, making your terminal more pleasing to the eye and personalized.

Simply execute the following command to open the interactive APP and intuitively browse and preview different terminal themes:

```sh
x theme
```

![x theme](/image/mod/theme.1_1.webp)

- In the interactive APP, you can conveniently select and adjust themes:
    - **Upper part** displays the theme list:
        - **Leftmost** is theme categories, such as `cvus`, `scv`, etc.;
        - **Middle part** represents different component combination schemes, such as `el` for concise style, `dracula` for dark style;
        - **Rightmost** is color schemes, such as `blue-1`, `orange-2`, etc.
    - **Lower part** displays the real-time preview effect of the currently selected theme, letting you experience before applying.

## View Currently Used Theme

Theme naming follows the format `<component_scheme/color_scheme>`, such as `el/1`, `el/blue-2`.

`el` represents the component combination scheme, `blue` represents blue as the main tone, `1` represents brighter colors, `2` represents darker colors.

```sh
x theme current
```

![x theme current](/image/mod/theme.1_2.webp)

## Set Theme

The `x theme` module has `120+` built-in themes. You can use the `x theme ls -a` command to quickly view all available themes.

If you want to change the terminal theme, you can use the `x theme use` command to apply a new theme in the global environment:

::::ul
::: li Apply theme `el`

```sh
x theme use el
```

:::
::: li Apply theme `dracula/orange-1`

```sh
x theme use dracula/orange-1
```

:::
::: li Random theme mode

```sh
x theme use random
```

:::
::::

![x theme use random](/image/mod/theme.1_3.webp)

::: tip
The `random` mentioned above is a random theme mode that automatically selects a different theme each time a new shell session is opened, keeping the terminal interface fresh. (Consider it an Easter egg theme~)
:::

---
[More] For more information about the theme module, please visit x-cmd official website - x-cmd.com/mod/theme
