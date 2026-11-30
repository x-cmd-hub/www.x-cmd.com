---
url: /mod/eget/rate.md
---
# x eget rate

Show GitHub API rate limit


::: tip Only GitHub is supported — api.github.com provides a /rate_limit endpoint returning remaining quota.
GitLab / Codeberg only report rate limit via per-response HTTP headers, with no standalone query endpoint, so they are unsupported.

Authenticated via EGET_GITHUB_TOKEN / GITHUB_TOKEN.
:::


## Examples

Show GitHub API rate limit (remaining / limit / reset time)

```sh
x eget rate
```

Short name equivalent to the default github

```sh
x eget rate gh
```

## Usage

```sh
x eget rate
```