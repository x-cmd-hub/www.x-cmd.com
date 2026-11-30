---
url: /mod/gg.md
---
# x gg

Search the web using Google Gemini AI. Combines Google Search with AI-generated answers.

Supports multiple output formats (markdown, raw), source citation, and model selection.

Results are cached for 1 hour by default.


::: tip Output modes:
--md: Markdown format (default in TTY)

--raw: Plain text without formatting

--source: Include source URLs (default: concurrent mode)

--source-detail: Include source with content preview

--source-raw: Include source URLs only

--no-source: No source URLs



Models: gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash

Providers: gemini (default), hub
:::


## Examples

Example: Search for x-cmd introduction

```sh
x gg "What is x-cmd?"
```

Example: Search without source URLs

```sh
x gg --no-source "Who won the euro 2024?"
```

Example: Get markdown formatted answer

```sh
x gg --md "Explain quantum computing"
```

Example: Get raw text output without formatting

```sh
x gg --raw "Current bitcoin price"
```

Example: Search with source URLs

```sh
x gg --source "Latest AI news"
```

Example: Search with detailed source content

```sh
x gg --source-detail "Python tutorial"
```

Example: Use specific model for complex questions

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

Example: Use flash model for faster response

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

Example: Set cache time to 5 minutes

```sh
x gg --cache-time 5m "Weather today"
```

Example: Set cache time to 1 day for stable content

```sh
x gg --cache-time 1d "Historical facts"
```

Example: Use hub provider for enterprise search

```sh
x gg --provider hub "Enterprise search"
```

Example: Pipe text to gg for explanation

```sh
echo "Explain this code" | x gg --md
```

## Usage

```sh
x gg <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Search query or request content |
