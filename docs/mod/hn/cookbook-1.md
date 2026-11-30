---
url: /mod/hn/cookbook-1.md
---

# x hn - Command Line Hacker News Browser

The `x hn` module provides a powerful command-line interface for browsing news and information on the Hacker News (HN) website. It allows you to view various HN posts in an interactive table format, with convenient link opening and data viewing functions.

## Quick Start

By default, `x hn` displays HN's top posts:

```bash
x hn
```

You can view other types of posts through the following commands:

::::ul
:::li New posts
`x hn new`
:::

:::li Best posts
`x hn best`
:::

:::li Ask posts
`x hn ask`
:::

:::li Show posts
`x hn show`
:::

:::li Job posts
`x hn job`
:::
::::

## View Post Details

Use the `item` subcommand to view the content of a specified post:

```bash
x hn item <item_id>
```

`<item_id>` is the post ID number. You can customize the output format through the following options:

::::ul
:::li `--browse`
Open the HN article comments page
:::

:::li `--link`
Open the HN article link page (if it exists)
:::

:::li `--reader`
Use jina reader to get information from the HN article link page
:::

:::li `--preview`
Display in preview style
:::

:::li `--csv`
Display in CSV style
:::

:::li `--json`
Display in JSON style
:::
::::

For example, view the comments page of the post with ID 12345:

```bash
x hn item 12345 --browse
```

## View User Information

Use the `user` subcommand to view HN user information:

```bash
x hn user <user_id>
```

`<user_id>` is the user ID number. Similarly, you can use `--app` (default, human-readable format), `--csv`, `--json` options to customize the output format.

## Calculate User's h-index

Use the `hi` or `hidx` subcommand to calculate a user's h-index:

```bash
x hn hi <user_id>
```

`<user_id>` is the user ID number.

## Configuration Management

`x hn` provides flexible configuration management functions:

::::ul
:::li `init`
Initialize configuration using interactive mode
:::

:::li `cfg`
Manage configuration items such as data storage time, data location, and proxy information. You can use `cfg set` to set configurations, `cfg cat` to view current configurations. `cfg clear` clears current session settings and restores defaults
:::
::::

## Search Using DuckDuckGo

`x hn` integrates DuckDuckGo search functionality, making it convenient for you to search for information on the Hacker News website:

::::ul
:::li `x hn : <keyword>`
Use DuckDuckGo to search for related information on the Hacker News website
:::

:::li `x hn :: <keyword>`
Use DuckDuckGo and AI to search for related information in Hacker News
:::
::::

## Other Features

* **Pagination:** `x hn` supports paginated display of large numbers of posts for easy browsing.
* **Translation:** Combined with other tools, such as `@zh` (Simplified Chinese translation), you can conveniently translate HN post content.
* **Data Range:** You can specify the range of posts to view, for example, `x hn top 11,20` to view the 11th to 20th top posts.

## Examples

::::ul
:::li View HN best posts and display in preview style
`x hn best --preview`
:::

:::li View HN top posts 11-20, output in JSON format
`x hn top --json 11,20`
:::

:::li Search for "nodejs" related information in Hacker News
`x hn : nodejs`
:::

:::li Search for "llama3" related information in Hacker News, using AI to assist with results
`x hn :: llama3`
:::

:::li Translate HN best posts preview style content (requires installation of corresponding translation tools)
`x hn best --preview | @zh`
:::
::::

Hope this documentation helps you use the `x hn` module better. For more information, please visit [https://x-cmd.com](https://x-cmd.com)
