---
url: /ja/mod/gemini/cli.md
---
# x gemini cli

Google が公式リリースした Gemini CLI の利用


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | ユーザーレベルの Gemini CLI における skill 机制の管理 |


### x gemini cli skill

ユーザーレベルの Gemini CLI における skill 机制の管理


- **使用例**:

anthropics の docx skill をグローバルユーザー環境で有効にする

```sh
x gemini cli skill use anthropics/docx
```

anthropics の docx skill をグローバルユーザー環境で無効にする

```sh
x gemini cli skill unuse anthropics/docx
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | 指定した Skill のインデックス情報を表示する |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | 利用可能な skill テンプレートを一覧表示する |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | 有効化済み skill の一覧 |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | ユーザーまたはプロジェクトに skill を追加する |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | ユーザーまたはプロジェクトから skill を削除する |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | グローバルユーザー環境で指定した Skill を有効にする |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | グローバルユーザー環境で指定した Skill を無効にする |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | 現在のプロジェクトのコンテキストファイルに基づいて推奨 skill リストを生成する |


### x gemini cli skill info

指定した Skill のインデックス情報を表示する


- **使用方法**:

```sh
x gemini cli skill info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill の ID を指定する |


### x gemini cli skill ll

利用可能な skill テンプレートを一覧表示する


- **使用方法**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

有効化済み skill の一覧


- **使用方法**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

ユーザーまたはプロジェクトに skill を追加する


- **使用方法**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 追加する Skill の ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--global`, `-g` | グローバルユーザー環境に skill を追加する |


### x gemini cli skill rm

ユーザーまたはプロジェクトから skill を削除する


- **使用方法**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 削除する Skill の ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--global`, `-g` | グローバルユーザー環境から skill を削除する |


### x gemini cli skill use

グローバルユーザー環境で指定した Skill を有効にする


- **使用方法**:

```sh
x gemini cli skill use <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill ID |


### x gemini cli skill unuse

グローバルユーザー環境で指定した Skill を無効にする


- **使用方法**:

```sh
x gemini cli skill unuse <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill ID |


### x gemini cli skill suggest

現在のプロジェクトのコンテキストファイルに基づいて推奨 skill リストを生成する


- **使用方法**:

```sh
x gemini cli skill suggest
```