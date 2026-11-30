---
url: /ja/mod/winget/proxy.md
---
# x winget proxy

winget が使用する現在のプロキシの表示または変更

## 使用例

winget が使用するプロキシを設定する

```sh
x winget proxy use http://127.0.0.1:8234
```

現在のシェルでのみ有効な一時プロキシを設定する（use より優先されます）

```sh
x winget proxy try http://127.0.0.1:8234
```

## 使用方法

```sh
x winget proxy
```