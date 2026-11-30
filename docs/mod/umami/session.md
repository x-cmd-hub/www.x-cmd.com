---
url: /mod/umami/session.md
---
# x umami session

Session related operations

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | Get website session statistics |


### x umami session stat

Get website session statistics


- **Examples**:

Get session stats (default interactive table)

```sh
x umami session stat x-cmd
```

Get session stats in JSON format

```sh
x umami session stat x-cmd --json
```

Get session stats in time range

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

Filter session stats by country

```sh
x umami session stat x-cmd --country CN
```

Filter session stats by OS

```sh
x umami session stat x-cmd --os linux
```

Filter session stats by browser

```sh
x umami session stat x-cmd --browser chrome
```

Filter session stats by device

```sh
x umami session stat x-cmd --device mobile
```

Filter session stats by URL

```sh
x umami session stat x-cmd --url /page
```

Filter session stats by referrer

```sh
x umami session stat x-cmd --referrer google.com
```

- **Usage**:

```sh
x umami session stat <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;websiteId&gt; |
