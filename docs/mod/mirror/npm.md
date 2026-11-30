---
url: /mod/mirror/npm.md
---
# x mirror npm

Setting the npm mirror for Javascript/Typescript development

## Examples

List available npm mirror sources

```sh
x mirror npm ls
```

Get the URL of the mirror source currently used by npm

```sh
x mirror npm current
```

Set up npm to use the Alibaba Cloud mirror source

```sh
x mirror npm set npmmirror
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | List the available mirror source |
| [x mirror npm set](#x-mirror-npm-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror npm current](#x-mirror-npm-current) | Get the current mirror source url |
| [x mirror npm unset](#x-mirror-npm-unset) | Reset the source to the original official |


### x mirror npm ls

List the available mirror source


- **Usage**:

```sh
x mirror npm ls
```

### x mirror npm set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror npm set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror npm current

Get the current mirror source url


- **Usage**:

```sh
x mirror npm current
```

### x mirror npm unset

Reset the source to the original official


- **Usage**:

```sh
x mirror npm unset
```