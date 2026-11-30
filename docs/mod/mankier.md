---
url: /mod/mankier.md
---
# x mankier

A command-line client tool for searching and browsing ManKier man pages via the ManKier API. For information about ManKier, please visit https://www.mankier.com/about

## Examples

Example: Explain tar command and its options

```sh
x mankier explain "tar -czvf"
```

Example: Explain 'jq -cr' command options

```sh
x mankier explain jq -cr
```

Example: Search man pages starting with 'ls'

```sh
x mankier query ls
```

Example: Search regex man pages with interactive UI

```sh
x mankier query --app regex
```

Example: Get detailed man page for jq.1

```sh
x mankier page jq.1
```

Example: Search nvme on ManKier via DDGo

```sh
x mankier : nvme
```

Example: Get NAME section content from tar man page

```sh
x mankier section NAME tar
```

Example: Get all reference links for tar man page

```sh
x mankier ref tar
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mankier explain](/mod/mankier/explain.md) | Explain a Shell Command |
| [x mankier query](/mod/mankier/query.md) | Search man pages |
| [x mankier page](/mod/mankier/page.md) | Get details for a man page |
| [x mankier section](/mod/mankier/section.md) | Get the contents of a section in a man page |
| [x mankier ref](/mod/mankier/ref.md) | Get all the connections from and to a man page |
| [x mankier ddgo](/mod/mankier/ddgo.md) | Search for relevant information on the ManKier website using DuckDuckGo |
