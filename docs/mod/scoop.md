---
url: /mod/scoop.md
---
# x scoop

Enhanced module based on scoop, providing auto-download, efficient search, mirror acceleration and command completion for seamless shell integration

## Examples

List installed applications

```sh
x scoop ls/list
```

Enable aria2 to download packages using multiple threads

```sh
x scoop aria2 enable
```

View detailed information about Telegram

```sh
x scoop info telegram --verbose
```

Do not use local cache, and re-download the latest Telegram from the remote source

```sh
x scoop install telegram --no-cache
```

View the currently available buckets

```sh
x scoop bucket list
```

Add known bucket

```sh
x scoop bucket add <bucket>
```

Add a bucket from other

```sh
x scoop bucket add <name> <repo>
```

Download from third-party bucket

```sh
x scoop install <bucket name>/<app_name>
```

Using native proxy  commands

```sh
x scoop config proxy 127.0.0.0:8888
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x scoop qs](/mod/scoop/qs.md) | Use scoop-search to quickly find available applications. |
| [x scoop aria2](/mod/scoop/aria2.md) | Enable/disable aria2 |
| [x scoop config](/mod/scoop/config.md) | Get or set configuration values |
| [x scoop proxy](/mod/scoop/proxy.md) | Using a proxy with the x-cmd proxy module |
| [x scoop mirror](/mod/scoop/mirror.md) | Display or change the current mirror used for Scoop |
| [x scoop ls](/mod/scoop/ls.md) | List installed applications |
| [x scoop la](/mod/scoop/la.md) | List all the software that can be installed |
| [x scoop ddgo](/mod/scoop/ddgo.md) | Use DuckDuckGo to search for relevant information on github.com/ScoopInstaller |
| [x scoop ddgoai](/mod/scoop/ddgoai.md) | Using DuckDuckGo and the AI module, summarize and filter relevant information from github.com/ScoopInstaller |
| [x scoop --](/mod/scoop/--.md) | Execute the native scoop command |
