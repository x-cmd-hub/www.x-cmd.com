---
url: /ja/mod/claude/attribution.md
---
# x claude attribution

AI 生成コンテンツの帰属設定を管理

## 使用例

デフォルトの AI 帰属メッセージを設定する

```sh
x claude attr use
```

既定の帰属を指定した Co-Authored-By メッセージに設定する

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

AI 帰属メッセージをグローバルに設定する

```sh
x claude attr use -g
```

現在の帰属設定を表示する

```sh
x claude attr cat
```

グローバル帰属設定を表示する

```sh
x claude attr cat -g
```

帰属の設定を削除する

```sh
x claude attr rm
```

グローバル帰属設定を削除する

```sh
x claude attr rm -g
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | コミットの归属メッセージを設定する |
| [x claude attribution rm](#x-claude-attribution-rm) | コミットの归属設定を削除する |
| [x claude attribution cat](#x-claude-attribution-cat) | 現在の帰属設定ファイルを表示する |


### x claude attribution use

コミットの归属メッセージを設定する


- **使用方法**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Co-Author 名を指定する |
| `--msg` |  |  |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-g`, `--global` | グローバルユーザー環境で帰属を設定する |


### x claude attribution rm

コミットの归属設定を削除する


- **使用方法**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-g`, `--global` | グローバルユーザー環境から帰属表記を削除する |


### x claude attribution cat

現在の帰属設定ファイルを表示する


- **使用方法**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-g`, `--global` | グローバルのユーザー環境の帰属情報を表示する |
