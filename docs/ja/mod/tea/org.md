---
url: /ja/mod/tea/org.md
---
# x tea org

組織管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | すべての組織を一覧表示 |
| [x tea org info](#x-tea-org-info) | 組織の詳細情報を表示 |
| [x tea org member](#x-tea-org-member) | 組織のメンバーシップ管理 |
| [x tea org repo](#x-tea-org-repo) | すべてのリポジトリを一覧表示 |


### x tea org ls

すべての組織を一覧表示


- **使用方法**:

```sh
x tea org ls
```

### x tea org info

組織の詳細情報を表示


- **使用例**:

x-cmd 組織の詳細を一覧表示

```sh
x tea org info x-cmd
```

- **使用方法**:

```sh
x tea org info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


### x tea org member

組織のメンバーシップ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | インタラクティブな UI で組織のメンバーシップを表示 |
| [x tea org member ll](#x-tea-org-member-ll) | 組織メンバーを一覧表示 |
| [x tea org member rm](#x-tea-org-member-rm) | 組織のメンバーシップを削除 |


### x tea org member ls

インタラクティブな UI で組織のメンバーシップを表示


- **使用例**:

インタラクティブな UI ですべての組織メンバーを一覧表示

```sh
x tea org membership ls --org mnnnx
```

- **使用方法**:

```sh
x tea org member|membership ls
```

### x tea org member ll

組織メンバーを一覧表示


- **使用例**:

ターミナルのテーブルですべての組織メンバーを一覧表示

```sh
x tea org membership ll --org mnnnx
```

- **使用方法**:

```sh
x tea org member|membership ll
```

### x tea org member rm

組織のメンバーシップを削除


- **使用方法**:

```sh
x tea org member|membership rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインのパス |


### x tea org repo

すべてのリポジトリを一覧表示


- **使用例**:

インタラクティブな UI で組織配下のすべてのプライベートリポジトリを一覧表示

```sh
x tea org repo ls x-cmd
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | インタラクティブな UI で組織のリポジトリを表示 |
| [x tea org repo ll](#x-tea-org-repo-ll) | 組織のリポジトリを一覧表示 |
| [x tea org repo create](#x-tea-org-repo-create) | 組織にリポジトリを作成する |


### x tea org repo ls

インタラクティブな UI で組織のリポジトリを表示


- **使用方法**:

```sh
x tea org repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x tea org repo ll

組織のリポジトリを一覧表示


- **使用方法**:

```sh
x tea org repo ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x tea org repo create

組織にリポジトリを作成する


- **使用例**:

&lt;org_path&gt; 組織に &lt;repo_name&gt; リポジトリを作成する

```sh
x tea org repo create <org_path>/<repo_name>
```

&lt;org_path&gt; 組織に &lt;repo_name&gt; リポジトリを作成する

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **使用方法**:

```sh
x tea org repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |
