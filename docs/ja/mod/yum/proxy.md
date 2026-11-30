---
url: /ja/mod/yum/proxy.md
---
# x yum proxy

yum が現在使用しているプロキシの表示または変更

## 使用例

yum が使用するプロキシを設定

```sh
x yum proxy use http://127.0.0.1:8234
```

現在のシェルでのみ有効な一時的なプロキシを設定

```sh
x yum proxy try http://127.0.0.1:8234
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | yum が使用するプロキシを設定 |
| [x yum proxy unuse](#x-yum-proxy-unuse) | yum が使用するプロキシを解除 |
| [x yum proxy try](#x-yum-proxy-try) | 現在のシェルでのみ有効なプロキシを設定 |
| [x yum proxy untry](#x-yum-proxy-untry) | 現在のシェルでのみ有効なプロキシを解除 |
| [x yum proxy run](#x-yum-proxy-run) | プロキシのコードを実行 |


### x yum proxy use

yum が使用するプロキシを設定


- **使用方法**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

yum が使用するプロキシを解除


- **使用方法**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

現在のシェルでのみ有効なプロキシを設定


- **使用方法**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

現在のシェルでのみ有効なプロキシを解除


- **使用方法**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

プロキシのコードを実行


- **使用方法**:

```sh
x yum proxy|--xproxy run
```