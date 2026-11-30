---
url: /ja/mod/cb/team.md
---
# x cb team

チーム管理

## 使用例

コードにアクセスできるチームを作成する

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

チームのリポジトリを一覧表示する

```sh
x cb team repo ls --id <team_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | 現在のユーザーまたは組織のチームを一覧表示する |
| [x cb team info](#x-cb-team-info) | 名前でチーム情報を取得する |
| [x cb team create](#x-cb-team-create) | チームを作成するには |
| [x cb team edit](#x-cb-team-edit) | チームを編集するには |
| [x cb team rm](#x-cb-team-rm) | チームを削除するには |
| [x cb team repo](#x-cb-team-repo) | 組織チームのリポジトリ管理 |
| [x cb team member](#x-cb-team-member) | チームメンバー管理 |


### x cb team ls

現在のユーザーまたは組織のチームを一覧表示する


- **使用例**:

現在のユーザーのチームを一覧表示する

```sh
x cb team ls
```

組織 &lt;org_path&gt; のチームを一覧表示する

```sh
x cb team ls --org <org_path>
```

- **使用方法**:

```sh
x cb team ls
```

### x cb team info

名前でチーム情報を取得する


- **使用方法**:

```sh
x cb team info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム ID |


### x cb team create

チームを作成するには


- **使用例**:

コードにアクセスできるチームを作成する

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **使用方法**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム名 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | リポジトリのセクションへのアクセスを許可する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--org` &lt;path&gt; | 組織のパス |
| `--description` &lt;desc&gt; | チームの説明 |
| `--units_map` &lt;json&gt; | リポジトリのセクションに対応する権限 (--units パラメータ) |
| `--permission` &lt;permission&gt; | チームのアクセス権限 |
| `--can_create_org_repo` | メンバーが組織内に新しいリポジトリを作成できる |
| `--includes_all_repositories` | チームはすべてのリポジトリにアクセスできる |
| `--json`, `-j` | 生の JSON データを出力する |


### x cb team edit

チームを編集するには


- **使用方法**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム ID |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | リポジトリのセクションへのアクセスを許可する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--name` &lt;name&gt; | チーム名 |
| `--description` &lt;desc&gt; | チームの説明 |
| `--units_map` &lt;json&gt; | リポジトリのセクションに対応する権限 (--units パラメータ) |
| `--permission` &lt;permission&gt; | チームのアクセス権限 |
| `--can_create_org_repo` | メンバーが組織内に新しいリポジトリを作成できる |
| `--includes_all_repositories` | チームはすべてのリポジトリにアクセスできる |
| `--json`, `-j` | 生の JSON データを出力する |


### x cb team rm

チームを削除するには


- **使用方法**:

```sh
x cb team rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム slug |


### x cb team repo

組織チームのリポジトリ管理


- **使用例**:

チームのリポジトリを一覧表示する

```sh
x cb team repo ls --id <team_id>
```

既存のリポジトリ &lt;repo&gt; をチームに追加する

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | チームのリポジトリを一覧表示する |
| [x cb team repo add](#x-cb-team-repo-add) | 既存のリポジトリをチームに追加する |
| [x cb team repo rm](#x-cb-team-repo-rm) | リポジトリを組織チームから削除する |


### x cb team repo ls

チームのリポジトリを一覧表示する


- **使用方法**:

```sh
x cb team repo ls
```

### x cb team repo add

既存のリポジトリをチームに追加する


- **使用例**:

既存のリポジトリ &lt;repo&gt; をチームに追加する

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **使用方法**:

```sh
x cb team repo add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 仓库名 |


### x cb team repo rm

リポジトリを組織チームから削除する


- **使用方法**:

```sh
x cb team repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 仓库名 |


### x cb team member

チームメンバー管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | 対話型 UI で組織メンバーを表示する |
| [x cb team member add](#x-cb-team-member-add) | チームメンバーを追加する |
| [x cb team member info](#x-cb-team-member-info) | チームメンバーの情報を表示する |
| [x cb team member rm](#x-cb-team-member-rm) | チームメンバーを削除する |


### x cb team member ls

対話型 UI で組織メンバーを表示する


- **使用例**:

対話型 UI ですべてのチームメンバーを一覧表示する

```sh
x cb team member ls --team x-cmd/yy
```

- **使用方法**:

```sh
x cb team member ls
```

### x cb team member add

チームメンバーを追加する


- **使用方法**:

```sh
x cb team member add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名 |
| `#n` |  |


### x cb team member info

チームメンバーの情報を表示する


- **使用方法**:

```sh
x cb team member info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名 |


### x cb team member rm

チームメンバーを削除する


- **使用方法**:

```sh
x cb team member rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名 |
| `#n` |  |
