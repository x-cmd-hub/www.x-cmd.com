---
url: /mod/tldr/cookbook-1.md
---

# x tldr - Your Command Line Cheat Sheet

Say goodbye to dry `man` pages and lengthy help documents! `x tldr` is like your personal command line cheat sheet, providing concise and clear command usage examples. It's like an experienced mentor, quickly guiding you to complete tasks when you need it.

## Interactive Exploration: One Command to Open the Command World

With just a simple `x tldr` command, you can open an interactive application to easily browse and search for usage examples of various commands. No more searching through massive documents—find the knowledge you need quickly, like browsing books in a library!

```sh
x tldr
```

![x tldr](/image/mod/tldr.1_1.webp)

Even cooler, `x tldr` integrates the powerful fuzzy search tool `fzf`! Using the `x tldr --fz` command, you can quickly input keywords and find the command examples you want, like playing a game. Say goodbye to tedious exact matching—fuzzy search doubles efficiency!

![x tldr --fz](/image/mod/tldr.1_2.en.webp)

::: tip Interactive Feature Overview
`x tldr --fz` has several practical interactive features:
:::

::::ul
:::li **System Switching**: Press `Ctrl-a` to quickly toggle between showing all system commands or only commands for your current system, meeting different platform query needs.
:::
:::li **View Switching**: Through `<TAB>` or `Ctrl-s`, you can cycle through three view modes—compact single-line, key info, and full list—to find the browsing style that suits you best.
:::
:::li **Layout Customization**: `Ctrl-r` lets you freely switch the preview window layout (hidden/bottom/right), while `Ctrl-w` controls whether preview content wraps, creating a personalized experience.
:::
:::li **Real-time Preview**: The right panel displays real-time tldr content for the selected command, allowing you to preview usage without leaving the current interface, then press Enter for detailed view.
:::
::::

- **x tldr**

  Since v0.6.5, `x tldr` integrates x-cmd modules and self-maintained TLDR documents, allowing users to retrieve content from multiple sources simultaneously through keywords.

- **China Region Optimization: tldr data hosted on Gitee**

  Since tldr data sources are hosted on GitHub, access may be restricted in China. The x-cmd team has compressed and packaged the data by language using xz and hosted it on Gitee, greatly improving download speed and experience for domestic users.


## Hands-On Practice: Easily Master Git Commands

Suppose you want to quickly learn `git` commands, just type:

```sh
x tldr git
```

![x tldr git](/image/mod/tldr.1_3.en.webp)

Simple, right? If you need more specific examples, such as `git clone`, just type:

```sh
x tldr git clone
```

![x tldr git clone](/image/mod/tldr.1_4.en.webp)

Instantly see concise and clear `git clone` usage examples to help you get started quickly!

## Customize Your Language: Speak Chinese, More Convenient!

`x tldr` supports multiple languages! Want to use Chinese? No problem! Use `zh` (Simplified Chinese) or `zh_TW` (Traditional Chinese) codes to set your preferred language:

```sh
x tldr --lang zh
```

::: tip
Want to know which languages are supported? Just type `x tldr --lang` to view the complete list!
:::

## Stay Updated: Always Master the Latest Command Tips

The command line world evolves daily, and `x tldr` is regularly updated too. Use the `x tldr --update` command to ensure you always have the latest command examples, staying at the forefront of technology!

```sh
x tldr --update
```
