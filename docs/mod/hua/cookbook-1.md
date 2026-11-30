---
url: /mod/hua/cookbook-1.md
---

# x hua - Your Pocket Chinese Classics Library

In the digital age, how can you conveniently appreciate the treasures of Chinese classical literature? The `x hua` command opens a door to the world of ancient wisdom and poetic beauty. It is more than just a command—it is like a portable study room, allowing you to easily browse timeless classics such as the *Classic of Poetry*, *Chu Ci*, and *Three Hundred Tang Poems* right in your terminal. For those who love Chinese culture and the command line, this is undoubtedly a tool worth exploring.

::: tip
Run `x hua` directly to enter the classics selection interface
:::

## One-Click Start: Overview of Chinese Cultural Classics

When you first encounter `x hua`, the most straightforward way is to run it without any parameters:

```sh
x hua
```

![hua_1](/image/mod/hua_1.webp)

After execution, a clear text selection interface will appear, listing many well-known classic titles:

* `sj`: *Classic of Poetry* (shījīng 诗经)
* `cc`: *Chu Ci* (chǔcí 楚辞)
* `ts`: *Three Hundred Tang Poems* (tángshī sānbǎi shǒu 唐诗三百首)
* `sc`: *Three Hundred Song Words* (sòngcí sānbǎi shǒu 宋词三百首)
* `qjs`: *Poems of a Thousand Families* (qiānjiā shī 千家诗)
* `dx`: *Da Xue* (dàxué 大学)
* `zy`: *Doctrine of the Mean* (zhōngyōng 中庸)
* `ly`: *The Analects* (lúnyǔ 论语)
* `mz`: *Mencius* (mèngzǐ 孟子)
* `gwgz`: *Guwen Guanzhi* (gǔwén guānzhǐ 古文观止)
* `caocao`: *Cao Cao's Poems* (cáocāo shījí 曹操诗集)

You can use the up and down arrow keys to navigate the list, and press Enter to select and enter the corresponding classic's reading interface.

After selecting a classic of interest, such as *The Analects*, press Enter. Next, you will enter a powerful interactive selection interface. Thanks to the integration of `fzf`, you can perform fast fuzzy searches.
In this interface:

::::ul
:::li Left Side
Displays the list of chapters in the classic. You can directly type keywords (such as the author "Li Bai" or the title "Quiet Night Thoughts") to filter the list in real-time
:::

:::li Right Side
Synchronously displays a preview of the content of the chapter currently under your cursor, allowing you to quickly browse before selecting and greatly improving search efficiency
:::
::::

![hua_2](/image/mod/hua_2.webp)

Once you find the chapter you want, press Enter again to confirm.
The full text of the chapter will be output completely and clearly to your terminal interface for you to savor. From selecting the classic to reading the full text, the entire process flows smoothly and seamlessly.

![hua_3](/image/mod/hua_3.webp)

## Full of Poetry: Exploring the Three Hundred Tang Poems

If you have a special fondness for Tang poetry and want to directly access the *Three Hundred Tang Poems*, `x hua` provides a convenient path. Simply type:

```sh
x hua ts
```

![hua_4](/image/mod/hua_4.webp)

::: tip
Here `ts` is the abbreviation for `tangshi300` (Three Hundred Tang Poems)
:::

After executing the command, you will skip the main menu and directly enter the dedicated chapter selection interface for the *Three Hundred Tang Poems*.

You can directly type keywords (such as poem titles, author names, or fragments of verses) for fuzzy searching, and `fzf` will filter matching results in real-time. The right side usually has a preview window displaying the full content of the currently selected poem in real-time. After finding your desired poem, press Enter to read the full poem clearly in the terminal.

## Rhyme of Song Words: Savoring the Three Hundred Song Words

Similar to querying Tang poetry, if you want to savor the grace and boldness of Song words, use the following command:

```sh
x hua sc
```

![hua_5](/image/mod/hua_5.webp)

`sc` is the abbreviation for `songci300` (Three Hundred Song Words). Similarly, this will open an `fzf`-driven interactive interface, allowing you to efficiently browse and search through the works in the *Three Hundred Song Words*.

The interface layout and operation methods are basically the same as the query interface for the *Three Hundred Tang Poems*, including information such as tune patterns, authors, and content previews. You can quickly locate Su Shi's "The Great River Flows East" or Li Qingzhao's "Seeking, Seeking" through keywords.

## Advanced Tips: Flexibly Adjusting the Reading Experience

When using the `fzf` interactive interface (such as when reading Tang and Song poetry), `x hua` also provides a very useful tip to optimize your reading experience:

::::ul
:::li `Ctrl-r`: Toggle Preview Window Layout
This shortcut allows you to switch between different preview modes, such as moving the preview window from the right to the bottom, or temporarily hiding the preview window to focus more on the list itself. This is very useful for different terminal window sizes or personal preferences
:::
::::

![hua_6](/image/mod/hua_6.webp)

`x hua` condenses the profound Chinese classics into the small command line. Through the convenience of modern CLI tools, it makes reading and retrieving classical literature more efficient and enjoyable than ever before. Whether you want to quickly look up a verse or systematically savor a classic, `x hua` can be your capable cultural assistant. Start your command-line cultural journey now!
