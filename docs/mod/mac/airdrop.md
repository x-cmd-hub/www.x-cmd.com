---
url: /mod/mac/airdrop.md
---
# x mac airdrop

Manage AirDrop

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac airdrop status](#x-mac-airdrop-status) | Check the current AirDrop visibility status |
| [x mac airdrop set](#x-mac-airdrop-set) | Set the AirDrop visibility mode |


### x mac airdrop status

Check the current AirDrop visibility status


- **Usage**:

```sh
x mac airdrop status
```

### x mac airdrop set

Set the AirDrop visibility mode


- **Examples**:

Check the current AirDrop visibility status

```sh
x mac airdrop status
```

Set AirDrop to be visible only to contacts

```sh
x mac airdrop set contacts
```

- **Usage**:

```sh
x mac airdrop set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Visibility mode<br>`everyone` &#124; `contacts` &#124; `off` |
