---
url: /ja/mod/hub/share.md
---
# x hub share

クラウドファイルの共有リンクを管理します（デフォルトは作成）。

ファイル名が .zip で終わる場合、バックエンドが自動的に展開して複数ファイルの共有を作成します。それ以外の場合は単一ファイルの共有を作成します。

## 使用例

クラウドファイル me:demo/example.txt の永続的な共有リンクを作成する

```sh
x hub share demo/example.txt
```

クラウドファイル me:demo/example.txt の有効期限 1 時間の共有リンクを作成する

```sh
x hub share --expires 3600 demo/example.txt
```

パスワード保護された共有リンクをクラウドファイル me:demo/example.txt 用に作成する

```sh
x hub share --password <password> demo/example.txt
```

ローカルファイル ./local.txt を直接アップロードして共有を作成する（クラウドファイルライブラリには入りません）

```sh
x hub share --file ./local.txt
```

ローカル画像を直接アップロードし、album/photo.jpg を URL の表示パスとして使う

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

クラウドの zip ファイルに対して複数ファイルの共有リンクを作成する（バックエンドは .zip の拡張子で自動展開します）

```sh
x hub share <path/to/archive.zip>
```

ローカルファイル site.zip を直接アップロードし、自動展開して複数ファイルの共有リンクを作成する

```sh
x hub share --file ./site.zip
```

zip を直接アップロードし、main.html をエントリに設定し、同名の既存フォルダーを強制上書きする

```sh
x hub share --file ./site.zip --entry main.html --force
```

## 使用方法

```sh
x hub share [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | クラウドファイルのパス（参照モード） |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | すべての共有リンクを一覧表示する |
| [x hub share rm](#x-hub-share-rm) | 共有リンクを削除する |
| [x hub share update](#x-hub-share-update) | 共有リンクの設定を更新する |


### x hub share ls

すべての共有リンクを一覧表示する


- **使用例**:

すべての共有リンクを一覧表示する

```sh
x hub share ls
```

すべての共有リンクを JSON 形式で一覧表示する

```sh
x hub share ls --json
```

指定したスペース配下の共有リンクを一覧表示する

```sh
x hub share ls --space <name>
```

- **使用方法**:

```sh
x hub share ls
```

### x hub share rm

共有リンクを削除する


- **使用例**:

共有リンク &lt;fileId&gt; を削除する

```sh
x hub share rm <fileId>
```

- **使用方法**:

```sh
x hub share rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイル ID |


### x hub share update

共有リンクの設定を更新する


- **使用例**:

共有リンク &lt;fileId&gt; でログインを必須にする

```sh
x hub share update --require-login <fileId>
```

共有リンク &lt;fileId&gt; の有効期限を 1 時間にリセットする

```sh
x hub share update --expires 3600 <fileId>
```

共有リンク &lt;fileId&gt; のアクセスパスワードを設定する

```sh
x hub share update --password <password> <fileId>
```

共有リンク &lt;fileId&gt; のアクセスパスワードを削除する

```sh
x hub share update --remove-password <fileId>
```

- **使用方法**:

```sh
x hub share update <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイル ID |
