---
url: /ja/mod/fjo/org.md
---
# x fjo org

組織管理

## 使用例

ユーザーが所属するすべての組織を一覧表示

```sh
x fjo org ls
```

対話型 UI ですべての組織メンバーを一覧表示

```sh
x fjo org membership ls --org x-cmd
```

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x fjo org repo create <org_path>/<repo_name>
```

対話型 UI で組織配下のすべてのリポジトリを一覧表示

```sh
x fjo org repo ls x-cmd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | すべての組織を一覧表示 |
| [x fjo org info](#x-fjo-org-info) | 組織情報を表示 |
| [x fjo org member](#x-fjo-org-member) | 組織メンバー管理 |
| [x fjo org repo](#x-fjo-org-repo) | 組織リポジトリ管理 |


### x fjo org ls

すべての組織を一覧表示


- **使用例**:

ユーザーが参加するすべての組織を一覧表示

```sh
x fjo org ls
```

ユーザー &lt;user&gt; が参加するすべての組織を一覧表示

```sh
x fjo org ls --user <user>
```

- **使用方法**:

```sh
x fjo org ls
```

### x fjo org info

組織情報を表示


- **使用例**:

x-cmd 組織の詳細を一覧表示

```sh
x fjo org info x-cmd
```

- **使用方法**:

```sh
x fjo org info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


### x fjo org member

組織メンバー管理


- **使用例**:

対話型 UI ですべての組織メンバーを一覧表示

```sh
x fjo org membership ls --org x-cmd
```

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除

```sh
x fjo org membership rm --org <org> <user>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | 対話型 UI で組織メンバーシップを表示 |
| [x fjo org member ll](#x-fjo-org-member-ll) | 組織メンバーを一覧表示 |
| [x fjo org member rm](#x-fjo-org-member-rm) | 組織メンバーシップを削除 |


### x fjo org member ls

対話型 UI で組織メンバーシップを表示


- **使用例**:

対話型 UI を使って x-cmd 組織のすべてのメンバーを一覧表示

```sh
x fjo org membership ls --org x-cmd
```

- **使用方法**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

組織メンバーを一覧表示


- **使用例**:

ターミナルテーブルを使って x-cmd 組織のすべてのメンバーを一覧表示

```sh
x fjo org membership ll --org x-cmd
```

- **使用方法**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

組織メンバーシップを削除


- **使用例**:

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除

```sh
x fjo org membership rm --org <org> <user>
```

- **使用方法**:

```sh
x fjo org member|membership rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインのパス |


### x fjo org repo

組織リポジトリ管理


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x fjo org repo create <org_path>/<repo_name>
```

x-cmd リポジトリをプライベートリポジトリに変更

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | 対話型 UI で組織リポジトリを表示 |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | 組織リポジトリを一覧表示 |
| [x fjo org repo create](#x-fjo-org-repo-create) | 組織リポジトリを作成 |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | 組織リポジトリの設定を編集 |


### x fjo org repo ls

対話型 UI で組織リポジトリを表示


- **使用例**:

対話型 UI で組織配下のすべてのリポジトリを一覧表示

```sh
x fjo org repo ls x-cmd
```

- **使用方法**:

```sh
x fjo org repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x fjo org repo ll

組織リポジトリを一覧表示


- **使用例**:

テーブルで組織配下のすべてのリポジトリを一覧表示

```sh
x fjo org repo ll x-cmd
```

- **使用方法**:

```sh
x fjo org repo ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x fjo org repo create

組織リポジトリを作成


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x fjo org repo create <org_path>/<repo_name>
```

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **使用方法**:

```sh
x fjo org repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x fjo org repo edit

組織リポジトリの設定を編集


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

リポジトリ「x-cmd」を「myrepo」に名前を変更

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **使用方法**:

```sh
x fjo org repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |
