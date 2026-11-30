---
url: /mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - Interactive UI and Mirror Management

## Interactive Software Search

Running the `x brew` command, **x-cmd** provides an `fzf` interactive APP where users can search for various software tools and installation information.

```sh
x brew
```

![x brew](/image/mod/brew.1_1.webp)

In the interactive APP, the left column shows package names of software tools, and the right panel displays installation information such as version and dependencies.

## Change Homebrew Mirror Source

`x brew` uses the `$HOMEBREW_PREFIX/etc/homebrew/brew.env` file to configure `Homebrew` download sources.

Use the following command to set `Homebrew` download source to Tsinghua University mirror:

```sh
x brew mirror set tuna
```

Additionally, `x brew` supports setting mirrors from Alibaba Cloud, USTC, and others. You can run `x brew mirror ls` to view them.

## Common Commands

::::ul
:::li Install Package
```sh
x brew install node
```
:::

:::li Search Package
```sh
x brew search python
```
:::

:::li List Installed
```sh
x brew list
```
:::

:::li Upgrade All
```sh
x brew upgrade all
```
:::
::::

::: tip
Experiencing slow downloads with Homebrew on macOS? Try `x brew mirror set tuna` to switch to Tsinghua mirror!
:::

---
[More] To learn more about the brew module, please visit x-cmd official website - x-cmd.com/mod/brew
