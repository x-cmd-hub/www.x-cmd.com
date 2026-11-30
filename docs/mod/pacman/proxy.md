---
url: /mod/pacman/proxy.md
---
# x pacman proxy

Display or change the current proxy used for pacman

## Examples

Set the proxy used for pacman

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

Set a temporary proxy that is only valid for the current Shell

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | Set the proxy used for pacman |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | Unset the proxy used for pacman |
| [x pacman proxy try](#x-pacman-proxy-try) | Set a proxy that is only valid for the current Shell |
| [x pacman proxy untry](#x-pacman-proxy-untry) | Unset a proxy that is only valid for the current Shell |
| [x pacman proxy run](#x-pacman-proxy-run) | Run the code of the proxy |


### x pacman proxy use

Set the proxy used for pacman


- **Usage**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

Unset the proxy used for pacman


- **Usage**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

Set a proxy that is only valid for the current Shell


- **Usage**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

Unset a proxy that is only valid for the current Shell


- **Usage**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

Run the code of the proxy


- **Usage**:

```sh
x pacman proxy|--xproxy run
```