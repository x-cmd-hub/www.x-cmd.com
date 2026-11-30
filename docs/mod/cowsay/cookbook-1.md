---
url: /mod/cowsay/cookbook-1.md
---

# x cowsay - Make Your Terminal Speak

Still using monotonous text output? Want to add some fun and personality to your command line interface? The `x cowsay` command is your secret weapon! It's a fun ASCII art module that lets a cute ASCII cow (or Tux the penguin we'll see later!) speak your message in a speech bubble in your terminal. Whether surprising colleagues or adding humor to script output, `x cowsay` handles it easily.

## Classic Cow, Speak Up!

The most basic and classic usage is to have an ASCII cow say what you specify. For example, want it to say "Hello world!"? Very simple:

```sh
x cowsay 'Hello world!'
```

After execution, you'll see this in your terminal:

![cowsay.1_1](/image/mod/cowsay.1_1.webp)

::: tip
When running in color-supported terminals, x-cmd thoughtfully adds rainbow colors to the cow
:::

Isn't it fun? The cow's expression combined with the speech bubble makes simple text messages instantly vivid. And if you run it directly in a color-supported terminal, `x-cmd` will thoughtfully add rainbow colors to the cow, making it even more eye-catching!

## Not Just Cows, Tux Penguin Arrives!

If you find cows a bit monotonous, or if you're a loyal Linux fan, `x cowsay` also prepares the cute Tux penguin for you! Just add the `tux` parameter before the message:

```sh
x cowsay tux 'Hello world!'
```

Now, Tux penguin will appear in your terminal with your "Hello world!" message:

![cowsay.1_2](/image/mod/cowsay.1_2.webp)

::: tip
Similarly, Tux will also be dressed in rainbow colors in color-supported terminals
:::

Instantly, your terminal is filled with geek style!

## Summary

`x cowsay` is a simple yet fun command. It not only adds color to your daily command-line work but also provides a unique way to prompt users when writing scripts. Go try it and make your terminal "speak" too!
