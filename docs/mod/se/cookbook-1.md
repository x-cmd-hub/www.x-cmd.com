---
url: /mod/se/cookbook-1.md
---

# x se - Stack Exchange Search Tool

The `x se` module is a powerful command-line tool for efficiently searching and browsing questions and answers on the Stack Exchange network. It supports multiple search methods and provides various output formats, making it easy for users to quickly find the information they need.

## Initial Configuration (No Configuration Needed)

The `x se` module can be used directly without any initial configuration.

## Search Questions

Use the `search` or `s` command to search for questions matching specific criteria.

```bash
x se search "how to use jq"
```

This command searches for questions containing "how to use jq" on the Stack Exchange network.

You can use the `-j` or `--json` parameter for JSON format output, the `-c` or `--csv` parameter for CSV format output, and the `--app` parameter to view results in interactive UI.

```bash
x se search -j "how to use jq"  # JSON output
x se search -c "how to use jq"  # CSV output
x se search --app "how to use jq" # Interactive UI
```

## Site-Specific Search

You can specify which Stack Exchange site to search by adding the site abbreviation after the search command. For example, to search for "how to use jq" on Ask Ubuntu:

```bash
x se :au search "how to use jq"
```

To view all supported site abbreviations, use the `x se site ls` command. You can also use `x se site domain <abbreviation>` to view the full domain name for an abbreviation.

## Get Question Answers

Use the `question` or `q` command to get answers for a specified question. You need to provide the question ID.

```bash
x se question 75261408
```

This command gets the answer for the question with ID 75261408. Similarly, you can use `-j`, `-c`, `--app` parameters to control output format and viewing method. The `--showall` parameter can display all answers for the question, rather than just the accepted answer.

```bash
x se question --app 75261408 # Interactive answer viewing
x se question --showall 75261408 # View all answers
```

## Get Specified Answer

Use the `answer` or `a` command to get detailed information for a specified answer. You need to provide the answer ID.

```bash
x se answer <answer_id>
```

## Use DuckDuckGo Search

The `x se ddgo` command allows you to use DuckDuckGo to search for information on Stack Exchange sites. You need to provide the site abbreviation and search content.

```bash
x se ddgo :stackoverflow "how to use python"
```

This command uses DuckDuckGo to search for "how to use python" on Stack Overflow.

::: tip
x se supports multiple output formats, including JSON, CSV, and interactive UI
:::

## Summary

The `x se` module provides a simple and easy-to-use command-line interface for efficiently searching and browsing the Stack Exchange network. With flexible search options and multiple output formats, it can meet the needs of different users. Please visit [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) for more information.
