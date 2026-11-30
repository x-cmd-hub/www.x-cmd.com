---
url: /mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - Enhance Terminal Experience

## Add Emojis to Command Line Prompt

The `x theme` module allows users to add various `emojis` to the command line prompt, making your terminal more personalized and fun.

For example, add a thumbs up (👍) emoji to the command line prompt of the current session or display the weather in Zhongshan on the current day:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/image/mod/theme.2_1.webp)

If you want to add certain `emojis` to the command line prompt in the global environment, you can use a command similar to the following:

```sh
x theme feature use emoji 👍
```

## Adjust Symbols in Command Line Prompt

The `x theme` module provides the function of modifying symbols in the command line prompt. If you are interested in certain cultures or symbols and want to display specific cultural symbols in the prompt, you can try the following commands.

For example, try changing the symbol of the command line prompt in the current session to characters of Taoist culture, or characters of Egyptian culture:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/image/mod/theme.2_2.webp)

## Use the transient feature

In order to allow users to focus more on the current operation when using the terminal and avoid being distracted by redundant information, the `x theme` module also provides a powerful feature - `transient`.

After enabling the transient function, the old command line prompt content will be automatically cleared each time a command is executed, reducing the display of irrelevant information.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/image/mod/theme.2_3.webp)

---
[More] If you want to learn more about the theme module, please visit the x-cmd official website - x-cmd.com/mod/theme
