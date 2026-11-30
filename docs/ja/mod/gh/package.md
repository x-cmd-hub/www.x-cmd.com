---
url: /ja/mod/gh/package.md
---
# x gh package

GitHub Packages 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | 所有者別にパッケージを一覧表示 |
| [x gh package info](#x-gh-package-info) | パッケージ情報を出力 |
| [x gh package rm](#x-gh-package-rm) | パッケージを削除 |
| [x gh package tag](#x-gh-package-tag) | パッケージタグ管理 |


### x gh package ls

所有者別にパッケージを一覧表示


- **使用例**:

GitHub 上の Google 組織のコンテナ関連パッケージを一覧表示

```sh
x gh package ls --owner google --package_type container
```

- **使用方法**:

```sh
x gh package ls
```

### x gh package info

パッケージ情報を出力


- **使用例**:

slo-generator パッケージの情報を表示

```sh
x gh package info --owner google --package_type container slo-generator
```

- **使用方法**:

```sh
x gh package info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |


### x gh package rm

パッケージを削除


- **使用例**:

slo-generator パッケージを削除

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **使用方法**:

```sh
x gh package rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |


### x gh package tag

パッケージタグ管理


- **使用例**:

slo-generator のすべてのタグを一覧表示

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | 所有者別にパッケージタグを一覧表示 |
| [x gh package tag info](#x-gh-package-tag-info) | 所有者のパッケージタグ情報を取得 |
| [x gh package tag rm](#x-gh-package-tag-rm) | 所有者のパッケージタグを削除 |


### x gh package tag ls

所有者別にパッケージタグを一覧表示


- **使用方法**:

```sh
x gh package tag ls
```

### x gh package tag info

所有者のパッケージタグ情報を取得


- **使用例**:

slo-generator パッケージのタグを取得（タグ ID 179480285）

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **使用方法**:

```sh
x gh package tag info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージバージョン ID（`x gh package tag ls` で取得） |


### x gh package tag rm

所有者のパッケージタグを削除


- **使用例**:

slo-generator パッケージのタグを削除（タグ ID 179480285）

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **使用方法**:

```sh
x gh package tag rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージバージョン ID（`x gh package tag ls` で取得） |
