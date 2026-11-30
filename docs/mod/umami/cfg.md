---
url: /mod/umami/cfg.md
---
# x umami cfg

Manage umami module configuration

## Usage

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | Output config item |
| [x umami cfg set](#x-umami-cfg-set) | Configure the Umami Module |


### x umami cfg cat

Output config item


- **Usage**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Configure the Umami Module


- **Examples**:

Set access token

```sh
x umami cfg set token=<your-token>
```

Set token and endpoint

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

Set token with profile

```sh
x umami cfg set token=<token> --profile myprofile
```

Show current configuration

```sh
x umami cfg cat
```

- **Usage**:

```sh
x umami cfg|--cfg set <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
