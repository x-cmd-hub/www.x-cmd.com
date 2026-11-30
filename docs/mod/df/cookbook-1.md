---
url: /mod/df/cookbook-1.md
---

# x df - Your Disk Space Management Master

In daily Linux or macOS system management, the `df` (disk free) command is our go-to assistant for checking file system disk space usage. However, sometimes we not only want to know how much space is used but also understand the mount attributes of these partitions. The `x df` command comes into play—it cleverly combines the output of the traditional `df` command and the `mount` command to provide you with a more comprehensive and readable disk information view.

`x df` not only enhances information display but also supports multiple output formats, including interactive TUI applications, CSV and TSV formats, and raw `df` output. Let's explore its powerful features together!

## Smart Default Experience: `x df`

When you run `x df` directly, it shows its "smart" side:

:::: ul
::: li **Stdout is a TUI**
Launches an interactive TUI to browse partitions: file system, type, sizes, usage, **Mounted_path**, **Mounted_attr**, and more.
:::
::: li **Stdout is redirected or piped**
Defaults to TSV for scripting and downstream text processing.
:::
::::

```sh
x df
```

The core advantage of this command is that it's not just a simple wrapper for `df`. It additionally executes the `mount` command, parses its output, and clearly appends the mount options (such as `rw`, `noatime`, `nodiratime`, etc.) for each partition to the results, giving you a clear understanding of partition characteristics.

![df.1_1](/image/mod/df.1_1.webp)

::: tip
**Header Description:**
On different operating systems, the headers output by `x df` will vary slightly to adapt to the characteristics of their respective `df` commands:

- **Linux / Windows:** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS:** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## CSV Format Output: `x df --csv`

For users who need to import disk information into spreadsheets (such as Excel, Google Sheets, LibreOffice Calc) or use it as input for other data processing programs, CSV (Comma-Separated Values) format is undoubtedly the best choice.

Using the `x df --csv` command, you can easily get comma-separated disk partition information. Each row represents a partition, fields are separated by commas, and include additional mount attributes provided by the `mount` command.

```sh
x df --csv
```

![df.1_2](/image/mod/df.1_2.webp)

This makes data analysis and report generation exceptionally simple.

## TSV Format Output: `x df --tsv`

TSV (Tab-Separated Values) format is another popular plain text data exchange format, especially popular in command-line tools and scripts, as it usually handles field values containing commas better.

The `x df --tsv` command outputs disk information separated by tabs. As mentioned earlier, this is also the default format when `x df` outputs to non-terminal environments.

```sh
x df --tsv
```

![df.1_3](/image/mod/df.1_3.webp)

This format is very suitable for subsequent processing with standard Unix tools like `awk`, `cut`, `sort`, etc.

## Raw Data Output: `x df --raw`

Sometimes, you may need to get the rawest output from the system's `df` command but want it to have some basic organization, such as sorting by file system name. The `x df --raw` option is designed for this purpose.

It executes the system's built-in `df` command (on Linux it's usually `df -aTh`, on macOS it's `df -aYkh`, unless using the `--numeric` option), then sorts its output (except for the header row).

```sh
x df --raw
```

![df.1_4](/image/mod/df.1_4.webp)

This option provides you with a clean, sorted basic `df` output, convenient for custom analysis or just quickly viewing raw data.

---

`x df` greatly enhances our ability to view and manage disk space by integrating `df` and `mount` information and providing flexible output options. Whether for interactive exploration, script automation processing, or data import analysis, `x df` can provide convenient and efficient solutions. Try it now and experience the convenience it brings!
