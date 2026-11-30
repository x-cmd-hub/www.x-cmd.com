---
url: /ja/mod/apt/proxy.md
---
# x apt proxy

apt が現在使用しているプロキシの表示または変更

## 使用例

apt が使用するプロキシを設定する

```sh
x apt proxy use http://127.0.0.1:8234
```

現在のシェルでのみ有効な一時的なプロキシを設定する

```sh
x apt proxy try http://127.0.0.1:8234
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | apt が使用するプロキシを設定する |
| [x apt proxy unuse](#x-apt-proxy-unuse) | apt が使用するプロキシを解除する |
| [x apt proxy try](#x-apt-proxy-try) | 現在のシェルでのみ有効なプロキシを設定する |
| [x apt proxy untry](#x-apt-proxy-untry) | 現在のシェルでのみ有効なプロキシを解除する |
| [x apt proxy run](#x-apt-proxy-run) | プロキシのコードを実行する |


### x apt proxy use

apt が使用するプロキシを設定する


- **使用方法**:

```sh
x apt proxy use
```

### x apt proxy unuse

apt が使用するプロキシを解除する


- **使用方法**:

```sh
x apt proxy unuse
```

### x apt proxy try

現在のシェルでのみ有効なプロキシを設定する


- **使用方法**:

```sh
x apt proxy try
```

### x apt proxy untry

現在のシェルでのみ有効なプロキシを解除する


- **使用方法**:

```sh
x apt proxy untry
```

### x apt proxy run

プロキシのコードを実行する


- **使用方法**:

```sh
x apt proxy run
```