---
url: /mod/wkp/cookbook-1.md
---

# x wkp - Wikipedia Search and Information Extraction

The `x wkp` module provides a set of convenient commands for searching Wikipedia and extracting information. It supports multiple search methods and output formats, and allows custom proxies and API endpoints.

## Initial Configuration

Before first use, it is recommended to use the `init` command for interactive initial configuration:

```bash
x wkp init
```

This command guides you through setting up network proxy (optional) and API endpoint (optional). You can also use the `--cfg` command for manual configuration:

```bash
# Set proxy
x wkp --cfg proxy=http://your_proxy:port

# Set API endpoint (optional)
x wkp --cfg endpoint=https://your_api_endpoint
```

View current session configuration:

```bash
x wkp --cfg cat
```

Clear current session configuration and restore defaults:

```bash
x wkp --cfg clear
```

## Searching Wikipedia Pages

Use the `search` command to search Wikipedia pages by title:

```bash
x wkp search OpenAI
```

This command outputs search results in text format by default. You can use the `-j` or `-y` parameters to output in JSON or YAML format:

```bash
# JSON format output
x wkp search -j OpenAI

# YAML format output
x wkp search -y OpenAI

# CSV format output
x wkp search --csv OpenAI

# View with interactive UI
x wkp search --app OpenAI
```

## Getting Page Excerpts

Use the `extract` command to get excerpts from specified Wikipedia pages:

```bash
x wkp extract OpenAI
```

You can also use `-j` or `-y` parameters to change the output format:

```bash
# JSON format output
x wkp extract -j OpenAI

# YAML format output
x wkp extract -y OpenAI
```

## Getting Search Suggestions

Use the `suggest` command to get Wikipedia search suggestions:

```bash
x wkp suggest OpenAI
```

## Using DuckDuckGo Search

Use the `ddgo` command to combine DuckDuckGo with Wikipedia search:

```bash
x wkp ddgo: OpenAI
```

This uses DuckDuckGo to search for Wikipedia information related to "OpenAI".

## Opening Wikipedia Pages

Use the `open` command to open the searched Wikipedia page in your default browser:

```bash
x wkp open OpenAI
```

## Quick Search and Extract

Use the `hop` command to quickly search for page titles and output the excerpt of the first result:

```bash
x wkp hop OpenAI
```

## Session Default Management

Use the `--cur` command to manage current session defaults:

```bash
# Set proxy
x wkp --cur set proxy=http://your_proxy:port

# Set API endpoint (optional)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp supports multiple output formats including text, JSON, YAML, CSV, and interactive UI
:::

## Summary

The `x wkp` module provides a powerful toolset for interacting with Wikipedia. With flexible commands and configuration options, you can easily search, extract, and browse Wikipedia information. Visit our homepage for more information: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
