---
url: /mod/apk/proxy.md
---
# x apk proxy

Display or change the current proxy used for apk

## Examples

Set the proxy used for apk

```sh
x apk proxy use http://127.0.0.1:8234
```

Set a temporary proxy that is only valid for the current Shell

```sh
x apk proxy try http://127.0.0.1:8234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | Set the proxy used for apk |
| [x apk proxy unuse](#x-apk-proxy-unuse) | Unset the proxy used for apk |
| [x apk proxy try](#x-apk-proxy-try) | Set a proxy that is only valid for the current Shell |
| [x apk proxy untry](#x-apk-proxy-untry) | Unset a proxy that is only valid for the current Shell |
| [x apk proxy run](#x-apk-proxy-run) | Run the code of the proxy |


### x apk proxy use

Set the proxy used for apk


- **Usage**:

```sh
x apk proxy use
```

### x apk proxy unuse

Unset the proxy used for apk


- **Usage**:

```sh
x apk proxy unuse
```

### x apk proxy try

Set a proxy that is only valid for the current Shell


- **Usage**:

```sh
x apk proxy try
```

### x apk proxy untry

Unset a proxy that is only valid for the current Shell


- **Usage**:

```sh
x apk proxy untry
```

### x apk proxy run

Run the code of the proxy


- **Usage**:

```sh
x apk proxy run
```