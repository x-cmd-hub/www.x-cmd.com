---
url: /mod/ddgo/cookbook-1.md
---

# x ddgo - Your Smart Command-Line DuckDuckGo Search Tool

DuckDuckGo is favored by many users for its privacy-focused features. The `x ddgo` command, as part of the `x-cmd` ecosystem, brings DuckDuckGo's search capabilities directly to your terminal, adding `x-cmd`'s unique convenience and AI intelligence on top, allowing you to access web information efficiently and accurately from the command line.

Whether you want to quickly look up information, conduct technical research, or have AI assist you in filtering and understanding search results, `x ddgo` can be your powerful assistant.

## Basic Search: Get Information Instantly

The most basic usage is straightforward—just add your search keywords after `x ddgo`.

```sh
x ddgo bash
```

![ddgo.1_1](/image/mod/ddgo.1_1.webp)

When executed, `x ddgo` connects to DuckDuckGo for searching. If your terminal is an interactive environment, it defaults to displaying search results in a clean, interactive "app" interface, typically including titles, summaries, and links. If in a non-interactive environment (e.g., piped output), it defaults to YAML format.

![ddgo.1_2](/image/mod/ddgo.1_2.webp)

::: tip
This default interactive interface is user-friendly. You can easily browse results and perform follow-up actions, such as opening links or copying content to the clipboard.
:::

## Precise Control of Result Count: `--top` Option

Sometimes, you may not need massive amounts of search results—just the most relevant ones. `x ddgo` provides the `--top` option, allowing you to specify the number of search results you want.

For example, if you want to get the top 10 search results about "bash":

```sh
x ddgo --top 10 bash
```

![ddgo.1_3](/image/mod/ddgo.1_3.webp)

This helps you focus more quickly on the most likely relevant top information, saving screening time.

## AI-Powered: Smart Filtering and Insights (`--ai`)

A highlight of `x ddgo` is its integrated AI capabilities. With the `--ai` option, you can have AI intervene in the search result processing flow, helping you evaluate information relevance and generate summaries.

- When you use `x ddgo --ai <your query>`:
    1. `x ddgo` first performs a standard DuckDuckGo search.
    2. It then passes the obtained results to an AI model (such as Gemini or OpenAI GPT).
    3. The AI model analyzes each search result, provides a relevance score (1-5, with 5 being the highest), and generates a short headline and comment explaining its scoring rationale.
    4. Finally, these AI-processed and enhanced results are presented to you in an interactive table application, sorted by AI score by default, letting you see at a glance the results AI considers most relevant.

Try this command to experience the difference AI brings:

```sh
x ddgo --ai bash
```

![ddgo.1_4](/image/mod/ddgo.1_4.webp)

In this interactive table, you can clearly see AI's evaluation of each result, including the score, AI-generated headline and comment, as well as the original search result title, summary, and link. This is very helpful for quickly filtering high-quality content from large amounts of information.

## Advanced Search and Formatted Output: `dump` and Output Options

The `dump` subcommand of `x ddgo` (usually also the default behavior) is the core for executing searches and outputting results. Combined with specific search syntax and output format options, you can achieve more advanced search needs.

For example, if you want to search for content about `jq` on the specific website `x-cmd.com` and want the results in JSON format:

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

![ddgo.1_5](/image/mod/ddgo.1_5.webp)

Here, `site:x-cmd.com` is standard DuckDuckGo search syntax for limiting the search scope. The `--json` option specifies the output format.

In addition to `--json`, the `dump` command supports multiple output formats to meet different scenario needs:

::::ul
:::li `--yml`
Output in YAML format
:::

:::li `--csv`
Output in CSV format
:::

:::li `--raw`
Output the raw HTML/text data obtained from DuckDuckGo (after preliminary parsing)
:::

:::li `--llm`
Output in a format suitable for direct input to Large Language Models (LLM) for further processing
:::

:::li `--app` (default when outputting to TTY)
Display as an interactive TUI application
:::
::::

::: tip
You can also use the `--nocache` option to ensure you always get the latest search results from the network rather than using local cache.
:::

## Summary

`x ddgo` is not just a simple DuckDuckGo command-line client. Through deep integration with `x-cmd`, especially the introduction of AI capabilities, it provides users with a powerful, intelligent, and highly customizable command-line search experience. Whether for daily queries or deep information mining, `x ddgo` is worth a try.
