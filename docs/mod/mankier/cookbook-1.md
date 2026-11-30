---
url: /mod/mankier/cookbook-1.md
---

# x mankier - ManKier Manual Page Search and Browse Tool

`x mankier` is a command-line tool for searching and browsing manual pages on ManKier. ManKier provides a large number of Unix command manual pages, and `x mankier` allows you to conveniently access and use this information.

## Explain Commands

Use the `explain` or `e` command to explain a shell command:

```bash
x mankier explain ls -l
```

This will return an explanation of the `ls -l` command.

## Search Manual Pages

Use the `query` or `q` command to search manual pages:

```bash
x mankier query grep
```

This will search all manual pages containing "grep". You can use `-j`, `-c`, `-y` parameters to output results in JSON, CSV, and YAML formats respectively. The `--app` parameter will display results in an interactive interface.

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## Get Manual Page Details

Use the `page` command to get detailed information about a specific manual page:

```bash
x mankier page grep.1
```

This will return the manual page content for the `grep` command. Similarly, `-j` and `-y` parameters can control the output format.

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## Get Manual Page Section Content

Use the `section` command to get content from a specific section of a manual page:

```bash
x mankier section grep.1 NAME
```

This will return the content of the "NAME" section in the `grep` command manual page. `--json` and `--txt` parameters control the output format.

## Get Manual Page Reference Information

Use the `ref` command to get all links pointing to and from a specified manual page:

```bash
x mankier ref grep.1
```

This will return all link information related to the `grep.1` manual page. The `-j` parameter can control the output format.

## Search Using DuckDuckGo

Use the `ddgo` or `:` command combined with DuckDuckGo to search for information on the ManKier website:

```bash
x mankier : awk
```

This will use DuckDuckGo to search for "awk" related information on the ManKier website.

::: tip
ManKier provides rich Unix command manual pages and is an excellent resource for learning Linux/Unix commands
:::

## More Information

Please visit [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier) for more information.
