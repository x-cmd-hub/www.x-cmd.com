---
url: /ja/mod/codex/skill.md
---
# x codex skill

ユーザーレベルの Codex で skill 仕組みを管理します

## 使用例

anthropics の docx skill をグローバルのユーザー環境で有効化します

```sh
x codex skill use anthropics/docx
```

anthropics の docx skill をグローバルのユーザー環境で無効化します

```sh
x codex skill unuse anthropics/docx
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | 指定した Skill のインデックス情報を表示します |
| [x codex skill ll](#x-codex-skill-ll) | 追加できる skill テンプレートを一覧表示します |
| [x codex skill ls](#x-codex-skill-ls) | 有効化されている skill のリスト |
| [x codex skill add](#x-codex-skill-add) | ユーザーまたはプロジェクトに skill を追加します |
| [x codex skill rm](#x-codex-skill-rm) | ユーザーまたはプロジェクトから skill を削除します |
| [x codex skill use](#x-codex-skill-use) | 指定した Skill をグローバルのユーザー環境で有効化します |
| [x codex skill unuse](#x-codex-skill-unuse) | 指定した Skill をグローバルのユーザー環境で無効化します |
| [x codex skill suggest](#x-codex-skill-suggest) | 現在のプロジェクトのコンテキストファイルに基づいて、推奨 skill リストを生成します。 |


### x codex skill info

指定した Skill のインデックス情報を表示します


- **使用方法**:

```sh
x codex skill info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill の ID を指定します |


### x codex skill ll

追加できる skill テンプレートを一覧表示します


- **使用方法**:

```sh
x codex skill ll
```

### x codex skill ls

有効化されている skill のリスト


- **使用方法**:

```sh
x codex skill ls
```

### x codex skill add

ユーザーまたはプロジェクトに skill を追加します


- **使用方法**:

```sh
x codex skill add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 追加する skill の ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--global`, `-g` | グローバルのユーザー環境に skill を追加します |


### x codex skill rm

ユーザーまたはプロジェクトから skill を削除します


- **使用方法**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 削除する skill の ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--global`, `-g` | グローバルのユーザー環境から skill を削除します |


### x codex skill use

指定した Skill をグローバルのユーザー環境で有効化します


- **使用方法**:

```sh
x codex skill use <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | skill の ID |


### x codex skill unuse

指定した Skill をグローバルのユーザー環境で無効化します


- **使用方法**:

```sh
x codex skill unuse <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | skill の ID |


### x codex skill suggest

現在のプロジェクトのコンテキストファイルに基づいて、推奨 skill リストを生成します。


- **使用方法**:

```sh
x codex skill suggest
```