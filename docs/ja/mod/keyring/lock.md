---
url: /ja/mod/keyring/lock.md
---
# x keyring lock

任意。macOS では実際にロックし、他の OS は no-op + 通知

## 使用例

macOS では実際にロック。Linux / Windows はデーモン管理のため no-op + 通知

```sh
x keyring lock
```

Windows の画面ロック(macOS / Linux は OS 独自の Cmd-Ctrl-Q / Super-L を使う)

```sh
x keyring lock --screen
```

## 使用方法

```sh
x keyring lock
```