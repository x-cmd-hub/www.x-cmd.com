---
url: /mod/ps/cookbook-1.md
---

# x ps - Your Next-Gen Process Viewer

In Linux or macOS systems, the `ps` command is an old friend for viewing running processes. But sometimes, the raw `ps` output can be information-heavy and not very intuitive for filtering and operations. Now, with `x ps`, you can manage and gain insights into your system processes in a more modern and friendly way. `x ps` not only provides clear process information but also enables interactive operations and easy output format conversion.

## Interactive Process Browser: `x ps`

Tired of scrolling through long process lists in the terminal? Simply run the `x ps` command, and it will launch an interactive process browser for you!

```sh
x ps
```

![ps.1_1](/image/mod/ps.1_1.webp)
<!-- *(Diagram: actual interface will display process list and operation options)* -->

This interactive interface (usually based on `x csv app`) displays process information in a clear table format, such as PID, CPU usage, memory usage, start time, command details, and more. Even better, you can:

:::: ul
::: li **Navigate**
Move through the process list with the arrow keys.
:::
::: li **Act on a process**
After you pick a row, a menu often lets you:

- Inspect details for that PID
- Send signals (TERM, INT, KILL, …)
- Run other quick actions

:::
::::

::: tip
This is like adding a graphical frontend to your `ps` command, yet it still runs in your terminal—lightweight and efficient.
:::

## CSV Format Output: `x ps --csv`

When you need to use process information for script processing, data analysis, or importing into spreadsheet software, CSV (Comma-Separated Values) format is undoubtedly the best choice. `x ps` provides a convenient `--csv` option to convert process information into structured CSV format with one click.

```sh
x ps --csv
```

![ps.1_2](/image/mod/ps.1_2.webp)
<!-- *(Diagram: showing ps aux results converted to CSV format)* -->

::: tip
This formatted output is very convenient for subsequent automated processing.
:::

## Pipes and JSON Output: `ps -ef | x ps --tojson`

The power of `x ps` also lies in its ability to perfectly combine with traditional `ps` commands and other tools through pipes. If you're used to the output of `ps -ef`, or need to convert process information to JSON format for API calls or web applications, `x ps` handles this with ease.

```sh
ps -ef | x ps --tojson
```

![ps.1_3](/image/mod/ps.1_3.webp)
<!-- *(Diagram: showing ps -ef output converted to JSON format)* -->

This command does several things:

1.  `ps -ef`: First, executes the standard `ps -ef` command, outputting raw process information.
2.  `|`: Passes the output of `ps -ef` to the next command through a pipe.
3.  `x ps --tojson`: `x ps` receives input from the pipe and intelligently converts it to JSON format. It internally attempts to parse the input in a ps-like format, then converts to CSV, and finally generates JSON.

---

`x ps` greatly enhances the usability and functionality of the traditional `ps` command by providing an interactive interface and flexible format conversion. Whether for daily process viewing and management or more complex script automation needs, `x ps` can help you make your command-line experience more efficient and enjoyable. Give it a try now!
