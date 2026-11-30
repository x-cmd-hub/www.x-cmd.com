---
url: /ja/mod/dnf/proxy.md
---
# x dnf proxy

dnf が現在使用しているプロキシを表示または変更する

## 使用例

dnf が使用するプロキシを設定する

```sh
x dnf proxy use http://127.0.0.1:8234
```

現在のシェルでのみ有効な一時的なプロキシを設定する（use より優先される）

```sh
x dnf proxy try http://127.0.0.1:8234
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | dnf が使用するプロキシを設定する |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | dnf が使用するプロキシの設定を解除する |
| [x dnf proxy try](#x-dnf-proxy-try) | 現在のシェルでのみ有効なプロキシを設定する |
| [x dnf proxy untry](#x-dnf-proxy-untry) | 現在のシェルでのみ有効なプロキシの設定を解除する |
| [x dnf proxy run](#x-dnf-proxy-run) | プロキシのコードを実行する |


### x dnf proxy use

dnf が使用するプロキシを設定する


- **使用方法**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

dnf が使用するプロキシの設定を解除する


- **使用方法**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

現在のシェルでのみ有効なプロキシを設定する


- **使用方法**:

```sh
x dnf proxy try
```

### x dnf proxy untry

現在のシェルでのみ有効なプロキシの設定を解除する


- **使用方法**:

```sh
x dnf proxy untry
```

### x dnf proxy run

プロキシのコードを実行する


- **使用方法**:

```sh
x dnf proxy run
```