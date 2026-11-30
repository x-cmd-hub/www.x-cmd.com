---
url: /mod/ddgo.md
---
# x ddgo

Internet search engine DuckDuckGo CLI

## Examples

Example: Search for bash information

```sh
x ddgo bash
```

Example: Get top 10 bash search results

```sh
x ddgo --top 10 bash
```

Example: AI-summarized bash search results

```sh
x ddgo --ai bash
```

Example: Search jq on x-cmd.com and output JSON

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

Example: Get 5 results for python tutorial

```sh
x ddgo dump --top 5 python tutorial
```

Example: View search results in interactive UI

```sh
x ddgo dump --app linux commands
```
## introduce

The ddgo module is a CLI tool for the internet search engine DuckDuckGo

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ddgo dump](/mod/ddgo/dump.md) | search and View results |
| [x ddgo --ai](/mod/ddgo/--ai.md) | Use AI to rate  the most relevant answers and summarize the corresponding content |
| [x ddgo init](/mod/ddgo/init.md) | Initialize the proy configuration using interactive mode |
| [x ddgo --cfg](/mod/ddgo/--cfg.md) | Manage proxy |
