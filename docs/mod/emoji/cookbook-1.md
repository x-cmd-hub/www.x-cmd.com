---
url: /mod/emoji/cookbook-1.md
---

# x emoji - Your Command-Line Emoji Assistant

Still troubled by inputting or finding specific emoji in the command line? Or want to know which category an emoji belongs to? The `x emoji` command is your powerful partner! It not only lets you easily browse and search massive amounts of emoji but also conveniently use them in scripts or documents, and even keep your local emoji library synchronized with Unicode standards.

Let's quickly get started with the core functions of `x emoji` through a few simple and practical examples!

::: tip Tip
`x emoji` is a powerful command-line tool supporting interactive browsing, precise filtering, data export, and automatic updates.
:::

## Interactive Exploration: Your Portable Emoji Encyclopedia

Sometimes, you may just want to browse what interesting emoji are available, or find one based on a general impression. In this case, the simplest and most direct way is to start `x emoji`'s interactive application.

Just enter in the terminal:

::::ul
::: li Run `x emoji`

```sh
x emoji
```

:::
::::

![emoji.1_1](/image/mod/emoji.1_1.webp)

:::: ul
::: li **Arrow navigation**
Move through the list with ↑/↓.
:::
::: li **Details pane**
Inspect the glyph, description, group, and related metadata.
:::
::: li **Search**
Most pickers bind `/` to search so you can jump quickly.
:::
::::

This is like having a constantly updated, readily available emoji dictionary—very intuitive and convenient.

## Precise Finding: Filter by Category and Subcategory

If you have a more specific target for the emoji you want, such as knowing it belongs to the "smileys" category under the "face-smiling" subcategory, the `x emoji ls` command can help you precisely locate it.

Suppose you want to find all emoji under the "smileys" (Smileys & Emotion) category, "face-smiling" (Smiling Faces) subcategory, you can operate like this:

::::ul
::: li List by category and subcategory

```sh
x emoji ls smileys face-smiling
```

:::
::::

![emoji.1_2](/image/mod/emoji.1_2.webp)

After execution, the terminal will list all emoji meeting these two conditions. This is very useful for quickly finding a series of related emoji, for example, when you want to use a set of specific theme emoji in an article or script comments.

::: tip Tip
You can view all available category and subcategory options through `x emoji ls --help`.
:::

## Data Export: CSV Format for Further Processing

`x emoji` not only lets you view emoji but also export results in different formats for subsequent processing. CSV (Comma-Separated Values) is a common tabular data format, easily parsed by various spreadsheet software or scripting languages.

If we want to export the results of the previous command (finding `smileys` category `face-smiling` subcategory emoji) in CSV format, just add the `--csv` parameter:

::::ul
::: li Export as CSV

```sh
x emoji ls smileys face-smiling --csv
```

:::
::::

![emoji.1_3](/image/mod/emoji.1_3.webp)

Each row represents an emoji, containing description, emoji character itself, subgroup, main group, Unicode code point, status, and Unicode version information. You can easily import this data into spreadsheets or analyze and use it with scripts.

## Stay Fresh: Update Your Emoji Library

The world of emoji is also constantly evolving. Unicode standards regularly release new emoji. To ensure your `x emoji` command uses the latest emoji list, you need to regularly update the local emoji resource package.

The update operation is very simple:

::::ul
::: li Update local emoji data

```sh
x emoji update
```

:::
::::

After executing this command, `x emoji` will download the latest emoji data file from official or mirror sources (such as `unicode.org` or its mirrors). It is recommended to run this command regularly to ensure you can access all the latest, coolest emoji!

::: warning Note
Regularly updating the emoji library ensures you use the latest emoji, but the first download may take some time depending on network speed.
:::

---

Through these `tldr` examples, we have mastered the core usage of the `x emoji` command. Whether quickly browsing, precise finding, data export, or staying updated, `x emoji` provides CLI users with a powerful and convenient emoji solution. Now, go try these commands in your terminal and add more fun and color to your command-line experience!
