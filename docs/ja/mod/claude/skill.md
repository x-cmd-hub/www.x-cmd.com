---
url: /ja/mod/claude/skill.md
---
# x claude skill

Claude の Skill を管理

## 使用例

利用可能な skill テンプレートを一覧表示する

```sh
x claude skill ll
```

ユーザーおよびプロジェクトディレクトリの Skill を一覧表示する

```sh
x claude skill ls
```

anthropics の docx skill を現在のプロジェクト環境に追加する

```sh
x claude skill add anthropics/docx
```

グローバルのユーザー環境で anthropics の docx Skill を有効にする

```sh
x claude skill use anthropics/docx
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | 指定した Skill のインデックス情報を表示する |
| [x claude skill ll](#x-claude-skill-ll) | 利用可能な skill テンプレートを一覧表示する |
| [x claude skill ls](#x-claude-skill-ls) | ユーザー範囲とプロジェクト範囲で利用可能なすべての Skill を一覧表示する |
| [x claude skill add](#x-claude-skill-add) | ユーザーまたはプロジェクトに Skill を追加する |
| [x claude skill rm](#x-claude-skill-rm) | ユーザーまたはプロジェクトから Skill を削除する |
| [x claude skill use](#x-claude-skill-use) | 指定した Skill をグローバルユーザー環境で有効にする（add --global と同等） |
| [x claude skill unuse](#x-claude-skill-unuse) | 指定した Skill をグローバルユーザー環境で無効にする（rm --global と同等） |
| [x claude skill suggest](#x-claude-skill-suggest) | 現在のプロジェクトのコンテキストファイルに基づいて、推奨 Skill リストを生成する。 |


### x claude skill info

指定した Skill のインデックス情報を表示する


- **使用方法**:

```sh
x claude skill info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill の ID を指定する |


### x claude skill ll

利用可能な skill テンプレートを一覧表示する


- **使用方法**:

```sh
x claude skill ll
```

### x claude skill ls

ユーザー範囲とプロジェクト範囲で利用可能なすべての Skill を一覧表示する


- **使用方法**:

```sh
x claude skill ls
```

### x claude skill add

ユーザーまたはプロジェクトに Skill を追加する


- **使用方法**:

```sh
x claude skill add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 追加する Skill ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--global`, `-g` | Skill をグローバルユーザー環境に追加する |


### x claude skill rm

ユーザーまたはプロジェクトから Skill を削除する


- **使用方法**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 削除する Skill ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--global`, `-g` | skill をグローバルユーザー環境から削除する |


### x claude skill use

指定した Skill をグローバルユーザー環境で有効にする（add --global と同等）


- **使用方法**:

```sh
x claude skill use <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 追加する Skill ID |


### x claude skill unuse

指定した Skill をグローバルユーザー環境で無効にする（rm --global と同等）


- **使用方法**:

```sh
x claude skill unuse <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 削除する Skill ID |


### x claude skill suggest

現在のプロジェクトのコンテキストファイルに基づいて、推奨 Skill リストを生成する。


- **使用方法**:

```sh
x claude skill suggest
```