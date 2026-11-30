---
url: /mod/jina/reader.md
---
# x jina reader

Get website data

## Examples

Retrieve the content of the x-cmd website, returned in Markdown format

```sh
x jina reader https://x-cmd.com
```

Retrieve the content of the x-cmd website, returned in HTML format

```sh
x jina reader --html https://x-cmd.com
```

Retrieve the content of the x-cmd website without using cache locally or on the server

```sh
x jina reader --nocache https://x-cmd.com
```

## Usage

```sh
x jina reader|r [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | website url |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--html` | Output the results in html format |
| `--txt` | Output the results in txt format |
| `--md` | Output the results in markdown format |
| `--nocache` | Without using cache on local and server |
| `--screenshot` | Output the screenshot |
| `--imagecaption` | Describe the content of the images on the website |
