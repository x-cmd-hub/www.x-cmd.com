---
url: /mod/apt/mirror.md
---
# x apt mirror

Setting the apt mirror for debian/ubuntu

## Examples

Set the apt mirror source to Tsinghua University mirror source (TUNA)

```sh
x apt mirror set tuna
```

List the available mirror source

```sh
x apt mirror ls
```

Restoring the mirror configuration

```sh
x apt mirror unset
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | List the available mirror source |
| [x apt mirror current](#x-apt-mirror-current) | Get the current mirror source url |
| [x apt mirror set](#x-apt-mirror-set) | Set the mirror source, select one from the current mirror source and then set it |
| [x apt mirror unset](#x-apt-mirror-unset) | Restoring the mirror configuration |


### x apt mirror ls

List the available mirror source


- **Usage**:

```sh
x apt mirror ls
```

### x apt mirror current

Get the current mirror source url


- **Usage**:

```sh
x apt mirror current
```

### x apt mirror set

Set the mirror source, select one from the current mirror source and then set it


- **Usage**:

```sh
x apt mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The mirror source name |


### x apt mirror unset

Restoring the mirror configuration


- **Usage**:

```sh
x apt mirror unset
```