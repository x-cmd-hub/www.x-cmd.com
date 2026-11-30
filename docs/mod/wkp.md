---
url: /mod/wkp.md
---
# x wkp

Search Wikipedia, get article extract

## Examples

Example: Search for 'AI' on Wikipedia

```sh
x wkp search AI
```

Example: Search with interactive UI

```sh
x wkp search AI --app
```

Example: Get article extract for 'OpenAI'

```sh
x wkp extract OpenAI
```

Example: Search and show first result extract

```sh
x wkp hop Python
```

Example: Get search suggestions for 'pythen'

```sh
x wkp suggest pythen
```

Example: Search OpenAI on Wikipedia via DDGo

```sh
x wkp : OpenAI
```

Example: Open Linux page in browser

```sh
x wkp open Linux
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wkp extract](/mod/wkp/extract.md) | Get extract from the page |
| [x wkp search](/mod/wkp/search.md) | Search Wikipedia pages by title |
| [x wkp suggest](/mod/wkp/suggest.md) | Get a Wikipedia search suggestion for query |
| [x wkp hop](/mod/wkp/hop.md) | Search for the page title and output an extract of the first result |
| [x wkp ddgo](/mod/wkp/ddgo.md) | Search for relevant information on the Wikipedia website using DuckDuckGo |
| [x wkp open](/mod/wkp/open.md) | Open the search Wikipedia page with the default browser |
| [x wkp init](/mod/wkp/init.md) | Initialize the configuration using interactive mode |
| [x wkp --cur](/mod/wkp/--cur.md) | current session default value management |
| [x wkp --cfg](/mod/wkp/--cfg.md) | Manage config item like proxy, API endpoint |
