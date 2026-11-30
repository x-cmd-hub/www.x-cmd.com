---
url: /mod/eget/html.md
---
# x eget html

Scrape the GitHub releases page HTML for release info (fallback when the API is rate-limited)


::: tip When api.github.com is rate-limited (60 req/hr unauthenticated quota exhausted), the download / use / snap paths automatically fall back to this HTML scraping path.
`x eget html <repo>` invokes the scraper directly without going through the API — handy for diagnosing what eget actually sees when rate-limited.

Mirrors the community's `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download`, but anchors owner/repo into the pattern to avoid wrong matches on multi-repo pages.

Output is a JSON object in the same `{tag_name, assets[]}` shape as the API path; digest is empty and size is 0 (the HTML page doesn't expose them).
:::


## Examples

Scrape the latest release (no API)

```sh
x eget html ljh-sh/zhhz
```

Scrape a specific tag

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## Usage

```sh
x eget html [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Specify release version tag |
