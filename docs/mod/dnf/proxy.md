---
url: /mod/dnf/proxy.md
---
# x dnf proxy

Display or change the current proxy used for dnf

## Examples

Set the proxy used for dnf

```sh
x dnf proxy use http://127.0.0.1:8234
```

Set a temporary proxy that is only valid for the current Shell

```sh
x dnf proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | Set the proxy used for dnf |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | Unset the proxy used for dnf |
| [x dnf proxy try](#x-dnf-proxy-try) | Set a proxy that is only valid for the current Shell |
| [x dnf proxy untry](#x-dnf-proxy-untry) | Unset a proxy that is only valid for the current Shell |
| [x dnf proxy run](#x-dnf-proxy-run) | Run the code of the proxy |


### x dnf proxy use

Set the proxy used for dnf


- **Usage**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

Unset the proxy used for dnf


- **Usage**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

Set a proxy that is only valid for the current Shell


- **Usage**:

```sh
x dnf proxy try
```

### x dnf proxy untry

Unset a proxy that is only valid for the current Shell


- **Usage**:

```sh
x dnf proxy untry
```

### x dnf proxy run

Run the code of the proxy


- **Usage**:

```sh
x dnf proxy run
```