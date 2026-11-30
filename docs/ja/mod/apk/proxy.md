---
url: /ja/mod/apk/proxy.md
---
# x apk proxy

apk が現在使用しているプロキシの表示または変更

## 使用例

apk が使用するプロキシを設定

```sh
x apk proxy use http://127.0.0.1:8234
```

現在の Shell でのみ有効な一時的なプロキシを設定（use より優先度が高い）

```sh
x apk proxy try http://127.0.0.1:8234
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | apk が使用するプロキシを設定 |
| [x apk proxy unuse](#x-apk-proxy-unuse) | apk が使用するプロキシを解除 |
| [x apk proxy try](#x-apk-proxy-try) | 現在の Shell でのみ有効なプロキシを設定 |
| [x apk proxy untry](#x-apk-proxy-untry) | 現在の Shell でのみ有効なプロキシを解除 |
| [x apk proxy run](#x-apk-proxy-run) | プロキシのコードを実行 |


### x apk proxy use

apk が使用するプロキシを設定


- **使用方法**:

```sh
x apk proxy use
```

### x apk proxy unuse

apk が使用するプロキシを解除


- **使用方法**:

```sh
x apk proxy unuse
```

### x apk proxy try

現在の Shell でのみ有効なプロキシを設定


- **使用方法**:

```sh
x apk proxy try
```

### x apk proxy untry

現在の Shell でのみ有効なプロキシを解除


- **使用方法**:

```sh
x apk proxy untry
```

### x apk proxy run

プロキシのコードを実行


- **使用方法**:

```sh
x apk proxy run
```