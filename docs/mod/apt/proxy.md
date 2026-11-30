---
url: /mod/apt/proxy.md
---
# x apt proxy

Display or change the current proxy used for apt

## Examples

Set the proxy used for apt

```sh
x apt proxy use http://127.0.0.1:8234
```

Set a temporary proxy that is only valid for the current Shell

```sh
x apt proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | Set the proxy used for apt |
| [x apt proxy unuse](#x-apt-proxy-unuse) | Unset the proxy used for apt |
| [x apt proxy try](#x-apt-proxy-try) | Set a proxy that is only valid for the current Shell |
| [x apt proxy untry](#x-apt-proxy-untry) | Unset a proxy that is only valid for the current Shell |
| [x apt proxy run](#x-apt-proxy-run) | Run the code of the proxy |


### x apt proxy use

Set the proxy used for apt


- **Usage**:

```sh
x apt proxy use
```

### x apt proxy unuse

Unset the proxy used for apt


- **Usage**:

```sh
x apt proxy unuse
```

### x apt proxy try

Set a proxy that is only valid for the current Shell


- **Usage**:

```sh
x apt proxy try
```

### x apt proxy untry

Unset a proxy that is only valid for the current Shell


- **Usage**:

```sh
x apt proxy untry
```

### x apt proxy run

Run the code of the proxy


- **Usage**:

```sh
x apt proxy run
```