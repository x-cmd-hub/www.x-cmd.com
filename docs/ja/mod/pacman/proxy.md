---
url: /ja/mod/pacman/proxy.md
---
# x pacman proxy

pacman が現在使用しているプロキシを表示または変更する

## 使用例

pacman が使用するプロキシを設定する

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

現在のシェルでのみ有効な一時プロキシを設定する

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | pacman が使用するプロキシを設定する |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | pacman が使用するプロキシの設定を解除する |
| [x pacman proxy try](#x-pacman-proxy-try) | 現在のシェルでのみ有効なプロキシを設定する |
| [x pacman proxy untry](#x-pacman-proxy-untry) | 現在のシェルでのみ有効なプロキシの設定を解除する |
| [x pacman proxy run](#x-pacman-proxy-run) | プロキシのコードを実行する |


### x pacman proxy use

pacman が使用するプロキシを設定する


- **使用方法**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

pacman が使用するプロキシの設定を解除する


- **使用方法**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

現在のシェルでのみ有効なプロキシを設定する


- **使用方法**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

現在のシェルでのみ有効なプロキシの設定を解除する


- **使用方法**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

プロキシのコードを実行する


- **使用方法**:

```sh
x pacman proxy|--xproxy run
```