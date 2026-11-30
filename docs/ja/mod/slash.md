---
url: /ja/mod/slash.md
---
# x slash

複数のエージェントツールディレクトリのコマンドとスキルを自動スキャンし、シェルから直接実行できる /command として登録します。

スキャン対象ディレクトリ: .claude, .agents, .codex, .config/opencode, .openclaw

commands/*.md と skills/*/SKILL.md の両形式に対応しています。

x agent request 経由で実行し、特定のエージェントプラットフォームに限定されません。

## 使用例

コンパイル済みの slash command を読み込む

```sh
x slash init
```

登録済みの slash command をすべて一覧表示する

```sh
x slash ls
```

review コマンドの登録設定を表示する

```sh
x slash get review
```

review コマンドを有効化する

```sh
x slash enable review
```

review コマンドを無効化する

```sh
x slash disable review
```

設定をチェックして自動的に復元する

```sh
x slash check
```

x slash run 経由で slash command を実行する

```sh
x slash run review "Check the changes in this PR"
```

例: 現在のコード変更を確認する

```sh
/review "Check the changes in this PR"
```

例: 複雑なコードを簡素化してリファクタリングする

```sh
/simplify "This logic is too complex"
```

例: セキュリティ監査を実行する

```sh
/security-review "Audit the authentication module"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x slash init](/ja/mod/slash/init.md) | シェル起動時にコンパイル済みの slash command を読み込む |
| [x slash ls](/ja/mod/slash/ls.md) | 登録済みの slash command をすべて一覧表示する |
| [x slash compile](/ja/mod/slash/compile.md) | shell 関数のコードをコンパイルする |
| [x slash cat](/ja/mod/slash/cat.md) | 現在の設定ファイルの内容を表示する |
| [x slash check](/ja/mod/slash/check.md) | 設定をチェックして自動的に復元する |
| [x slash get](/ja/mod/slash/get.md) | 指定した slash command の設定を取得する |
| [x slash enable](/ja/mod/slash/enable.md) | 指定した slash command を有効化する |
| [x slash disable](/ja/mod/slash/disable.md) | 指定した slash command を無効化する |
| [x slash run](/ja/mod/slash/run.md) | x agent request 経由で指定した slash command を実行する |
