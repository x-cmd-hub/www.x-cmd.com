---
url: /ja/mod/env/depend.md
---
# x env depend

パッケージの依存関係を確認する

## 使用例

インストール済みパッケージのうち node に依存するものを調べる

```sh
x env depend dependency node
```

ts-node パッケージの依存関係を調べる

```sh
x env depend dependent ts-node
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | 指定したパッケージの依存関係を調べる |
| [x env depend dependency](#x-env-depend-dependency) | 指定したソフトウェアに依存するインストール済みパッケージを調べる |


### x env depend dependent

指定したパッケージの依存関係を調べる


- **使用方法**:

```sh
x env depend dependent
```

### x env depend dependency

指定したソフトウェアに依存するインストール済みパッケージを調べる


- **使用方法**:

```sh
x env depend dependency
```