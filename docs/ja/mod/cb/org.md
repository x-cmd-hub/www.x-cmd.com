---
url: /ja/mod/cb/org.md
---
# x cb org

組織管理

## 使用例

ユーザーが参加するすべての組織を一覧表示する

```sh
x cb org ls
```

対話型 UI ですべての組織メンバーを一覧表示する

```sh
x cb org membership ls --org x-cmd
```

&lt;org_path&gt; 組織に &lt;repo_name&gt; リポジトリを作成する

```sh
x cb org repo create <org_path>/<repo_name>
```

対話型 UI で組織配下のすべてのリポジトリを一覧表示する

```sh
x cb org repo ls x-cmd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | すべての組織を一覧表示 |
| [x cb org info](#x-cb-org-info) | 組織情報を表示 |
| [x cb org member](#x-cb-org-member) | 組織メンバー管理 |
| [x cb org repo](#x-cb-org-repo) | 組織リポジトリ管理 |


### x cb org ls

すべての組織を一覧表示


- **使用例**:

ユーザーが参加するすべての組織を一覧表示

```sh
x cb org ls
```

ユーザー &lt;user&gt; が参加するすべての組織を一覧表示

```sh
x cb org ls --user <user>
```

- **使用方法**:

```sh
x cb org ls
```

### x cb org info

組織情報を表示


- **使用例**:

x-cmd 組織の詳細を一覧表示

```sh
x cb org info x-cmd
```

- **使用方法**:

```sh
x cb org info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


### x cb org member

組織メンバー管理


- **使用例**:

対話型 UI ですべての組織メンバーを一覧表示

```sh
x cb org membership ls --org x-cmd
```

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除

```sh
x cb org membership rm --org <org> <user>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | 対話型 UI で組織メンバーシップを表示 |
| [x cb org member ll](#x-cb-org-member-ll) | 組織メンバーを一覧表示 |
| [x cb org member rm](#x-cb-org-member-rm) | 組織メンバーシップを削除 |


### x cb org member ls

対話型 UI で組織メンバーシップを表示


- **使用例**:

対話型 UI を使って x-cmd 組織のすべてのメンバーを一覧表示

```sh
x cb org membership ls --org x-cmd
```

- **使用方法**:

```sh
x cb org member|membership ls
```

### x cb org member ll

組織メンバーを一覧表示


- **使用例**:

ターミナルテーブルを使って x-cmd 組織のすべてのメンバーを一覧表示

```sh
x fjo org membership ll --org x-cmd
```

- **使用方法**:

```sh
x cb org member|membership ll
```

### x cb org member rm

組織メンバーシップを削除


- **使用例**:

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除

```sh
x cb org membership rm --org <org> <user>
```

- **使用方法**:

```sh
x cb org member|membership rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインのパス |


### x cb org repo

組織リポジトリ管理


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x cb org repo create <org_path>/<repo_name>
```

x-cmd リポジトリをプライベートリポジトリに変更

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | 対話型 UI で組織リポジトリを表示 |
| [x cb org repo ll](#x-cb-org-repo-ll) | 組織リポジトリを一覧表示 |
| [x cb org repo create](#x-cb-org-repo-create) | 組織リポジトリを作成 |
| [x cb org repo edit](#x-cb-org-repo-edit) | 組織リポジトリの設定を編集 |


### x cb org repo ls

対話型 UI で組織リポジトリを表示


- **使用例**:

対話型 UI で組織配下のすべてのリポジトリを一覧表示

```sh
x cb org repo ls x-cmd
```

- **使用方法**:

```sh
x cb org repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x cb org repo ll

組織リポジトリを一覧表示


- **使用例**:

テーブルで組織配下のすべてのリポジトリを一覧表示

```sh
x cb org repo ll x-cmd
```

- **使用方法**:

```sh
x cb org repo ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x cb org repo create

組織リポジトリを作成


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x cb org repo create <org_path>/<repo_name>
```

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **使用方法**:

```sh
x cb org repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x cb org repo edit

組織リポジトリの設定を編集


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

リポジトリ「x-cmd」を「myrepo」に名前を変更

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **使用方法**:

```sh
x cb org repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |
