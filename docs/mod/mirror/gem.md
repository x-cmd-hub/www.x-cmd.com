---
url: /mod/mirror/gem.md
---
# x mirror gem

Setting the gem mirror for Ruby development

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | List the available mirror source |
| [x mirror gem current](#x-mirror-gem-current) | Get the current mirror source url |
| [x mirror gem set](#x-mirror-gem-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x mirror gem unset](#x-mirror-gem-unset) | Reset the source to the original official |


### x mirror gem ls

List the available mirror source


- **Usage**:

```sh
x mirror gem ls
```

### x mirror gem current

Get the current mirror source url


- **Usage**:

```sh
x mirror gem current
```

### x mirror gem set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x mirror gem set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x mirror gem unset

Reset the source to the original official


- **Usage**:

```sh
x mirror gem unset
```