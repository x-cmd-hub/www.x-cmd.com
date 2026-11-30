---
url: /mod/yum/proxy.md
---
# x yum proxy

Display or change the current proxy used for yum

## Examples

Set the proxy used for yum

```sh
x yum proxy use http://127.0.0.1:8234
```

Set a temporary proxy that is only valid for the current Shell

```sh
x yum proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | Set the proxy used for yum |
| [x yum proxy unuse](#x-yum-proxy-unuse) | Unset the proxy used for yum |
| [x yum proxy try](#x-yum-proxy-try) | Set a proxy that is only valid for the current Shell |
| [x yum proxy untry](#x-yum-proxy-untry) | Unset a proxy that is only valid for the current Shell |
| [x yum proxy run](#x-yum-proxy-run) | Run the code of the proxy |


### x yum proxy use

Set the proxy used for yum


- **Usage**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

Unset the proxy used for yum


- **Usage**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

Set a proxy that is only valid for the current Shell


- **Usage**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

Unset a proxy that is only valid for the current Shell


- **Usage**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

Run the code of the proxy


- **Usage**:

```sh
x yum proxy|--xproxy run
```