---
url: /mod/webtop/home.md
---
# x webtop home

Managing the HOME directory mapping for the webtop container

## Examples

Show me the mapped path for the webtop container's HOME directory

```sh
x webtop home get
```

Jump to the HOME directory mapped to the x-webtop-40000 container

```sh
x webtop home cd x-webtop-40000
```

Delete the HOME directory mapping of the x-webtop-40000 container

```sh
x webtop home rm x-webtop-40000
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | Show me the mapped path for the webtop container's HOME directory |
| [x webtop home cd](#x-webtop-home-cd) | Jump to the HOME directory mapped to the webtop container |
| [x webtop home ls](#x-webtop-home-ls) | Check the HOME directory mapped to the webtop container (Interactive apps are enabled by default) |
| [x webtop home rm](#x-webtop-home-rm) | Remove the HOME directory mapping from the webtop container |


### x webtop home get

Show me the mapped path for the webtop container's HOME directory


- **Usage**:

```sh
x webtop home get
```

### x webtop home cd

Jump to the HOME directory mapped to the webtop container


- **Usage**:

```sh
x webtop home cd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Webtop containers |


### x webtop home ls

Check the HOME directory mapped to the webtop container (Interactive apps are enabled by default)


- **Usage**:

```sh
x webtop home ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--app` | Activate the interactive app |
| `--raw` | Show the original data |


### x webtop home rm

Remove the HOME directory mapping from the webtop container


- **Usage**:

```sh
x webtop home rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Webtop containers |
