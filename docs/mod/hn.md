---
url: /mod/hn.md
---
# x hn

Browse Hacker News in the Command-line, default show top posts. You can open HN and article links with o and u

## Examples

Example: View HN top posts

```sh
x hn
```

Example: View HN new posts

```sh
x hn new
```

Example: View HN best posts

```sh
x hn best
```

Example: View HN ask posts

```sh
x hn ask
```

Example: View HN show posts

```sh
x hn show
```

Example: View HN job posts

```sh
x hn job
```

Example: Search nodejs on Hacker News

```sh
x hn : nodejs
```

Example: AI-assisted search for llama3

```sh
x hn :: llama3
```

Example: View post with ID 12345

```sh
x hn item 12345
```

Example: View user dang's profile

```sh
x hn user dang
```

Example: Calculate h-index for user dang

```sh
x hn hi dang
```

Example: View top posts 11-20 in JSON format

```sh
x hn top --json 11,20
```

Example: View best posts in preview mode

```sh
x hn best --preview
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hn new](/mod/hn/new.md) | Display HN new posts |
| [x hn top](/mod/hn/top.md) | Display HN top posts |
| [x hn best](/mod/hn/best.md) | Display HN best posts |
| [x hn ask](/mod/hn/ask.md) | Display HN ask posts |
| [x hn show](/mod/hn/show.md) | Display HN show posts |
| [x hn job](/mod/hn/job.md) | Display HN job posts |
| [x hn item](/mod/hn/item.md) | View the contents of the specified post |
| [x hn user](/mod/hn/user.md) | View user data information |
| [x hn hi](/mod/hn/hi.md) | Computing user's h-index |
| [x hn init](/mod/hn/init.md) | Initialize the configuration using interactive mode |
| [x hn cfg](/mod/hn/cfg.md) | Manage config item like data storage time, data location, and proxy, etc |
| [x hn cur](/mod/hn/cur.md) | current session default value management |
| [x hn ddgo](/mod/hn/ddgo.md) | Search for information on the Hacker News website using DuckDuckGo |
| [x hn ddgoai](/mod/hn/ddgoai.md) | Search for information on the Hacker News website using DuckDuckGo and AI |
