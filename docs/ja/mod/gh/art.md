---
url: /ja/mod/gh/art.md
---
# x gh art

`x gh action artifact` の短縮エイリアス

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | 所有者を指定してアーティファクトを対話的に表示 |
| [x gh art ll](#x-gh-art-ll) | リポジトリのアーティファクトを一覧表示する |
| [x gh art info](#x-gh-art-info) | ワークフロー実行のアーティファクトの詳細情報を取得する |
| [x gh art rm](#x-gh-art-rm) | リポジトリのアーティファクトを削除する |
| [x gh art download](#x-gh-art-download) | リポジトリのアーティファクトからアーティファクトをダウンロードする |


### x gh art ls

所有者を指定してアーティファクトを対話的に表示


- **使用例**:

ワークフロー情報を表示する対話型テーブル

```sh
x gh action artifact ls -r x-cmd/xx
```

- **使用方法**:

```sh
x gh art ls
```

### x gh art ll

リポジトリのアーティファクトを一覧表示する


- **使用例**:

ワークフロー情報を表示するターミナルテーブル

```sh
x gh action artifact ll -r x-cmd/xx
```

- **使用方法**:

```sh
x gh art ll
```

### x gh art info

ワークフロー実行のアーティファクトの詳細情報を取得する


- **使用例**:

x-cmd/xx リポジトリのワークフロー ID 1587823767 のビルドアーティファクトの詳細を取得する

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **使用方法**:

```sh
x gh art info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アーティファクト ID (`x gh action artifact ls` で取得) |


### x gh art rm

リポジトリのアーティファクトを削除する


- **使用例**:

x-cmd/xx リポジトリのワークフロー ID 1587823767 のビルドアーティファクトを削除する

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **使用方法**:

```sh
x gh art rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アーティファクト ID (`x gh action artifact ls` で取得) |


### x gh art download

リポジトリのアーティファクトからアーティファクトをダウンロードする


- **使用例**:

x-cmd/xx リポジトリからワークフロー実行 1587823767 のビルドアーティファクトをダウンロードする

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

`x-cmd/xx` リポジトリのワークフロー ID 1587823767 のビルドアーティファクトを現在のディレクトリにダウンロードする

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **使用方法**:

```sh
x gh art download|install <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アーティファクト ID (`x gh action artifact ls` で取得) |
