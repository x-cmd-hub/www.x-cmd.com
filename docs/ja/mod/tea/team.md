---
url: /ja/mod/tea/team.md
---
# x tea team

チーム管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | 現在のユーザーまたは組織のチームを一覧表示する |
| [x tea team info](#x-tea-team-info) | 名前でチーム情報を取得する |
| [x tea team create](#x-tea-team-create) | チームを作成する |
| [x tea team edit](#x-tea-team-edit) | チームを編集する |
| [x tea team rm](#x-tea-team-rm) | チームを削除する |
| [x tea team repo](#x-tea-team-repo) | 組織チームのリポジトリ管理 |
| [x tea team member](#x-tea-team-member) | チームメンバーの管理 |


### x tea team ls

現在のユーザーまたは組織のチームを一覧表示する


- **使用例**:

現在のユーザーのチームを一覧表示する

```sh
x tea team ls
```

&lt;org_path&gt; 組織のチームを一覧表示する

```sh
x tea team ls --org <org_path>
```

- **使用方法**:

```sh
x tea team ls
```

### x tea team info

名前でチーム情報を取得する


- **使用方法**:

```sh
x tea team info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム ID |


### x tea team create

チームを作成する


- **使用例**:

コードにアクセスできるチームを作成する

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **使用方法**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

チームを編集する


- **使用方法**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

チームを削除する


- **使用方法**:

```sh
x tea team rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム slug |


### x tea team repo

組織チームのリポジトリ管理


- **使用例**:

チームのリポジトリを一覧表示する

```sh
x tea team repo ls --id <team_id>
```

既存のリポジトリ &lt;repo&gt; をチームに追加する

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | チームのリポジトリを一覧表示する |
| [x tea team repo add](#x-tea-team-repo-add) | 既存のリポジトリをチームに追加する |
| [x tea team repo rm](#x-tea-team-repo-rm) | 組織チームからリポジトリを削除する |


### x tea team repo ls

チームのリポジトリを一覧表示する


- **使用方法**:

```sh
x tea team repo ls
```

### x tea team repo add

既存のリポジトリをチームに追加する


- **使用例**:

既存のリポジトリ &lt;repo&gt; をチームに追加する

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **使用方法**:

```sh
x tea team repo add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 仓库名 |


### x tea team repo rm

組織チームからリポジトリを削除する


- **使用方法**:

```sh
x tea team repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 仓库名 |


### x tea team member

チームメンバーの管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | 対話型 UI で組織のメンバーを表示する |
| [x tea team member add](#x-tea-team-member-add) | チームメンバーを追加する |
| [x tea team member info](#x-tea-team-member-info) | チームメンバーの情報を表示する |
| [x tea team member rm](#x-tea-team-member-rm) | チームメンバーを削除する |


### x tea team member ls

対話型 UI で組織のメンバーを表示する


- **使用例**:

対話型 UI ですべてのメンバーを一覧表示する

```sh
x tea team member ls --team x-cmd/yy
```

- **使用方法**:

```sh
x tea team member ls
```

### x tea team member add

チームメンバーを追加する


- **使用方法**:

```sh
x tea team member add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名 |
| `#n` |  |


### x tea team member info

チームメンバーの情報を表示する


- **使用方法**:

```sh
x tea team member info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名 |


### x tea team member rm

チームメンバーを削除する


- **使用方法**:

```sh
x tea team member rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名 |
| `#n` |  |
