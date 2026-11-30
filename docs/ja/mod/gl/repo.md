---
url: /ja/mod/gl/repo.md
---
# x gl repo

リポジトリ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | 所有者のリポジトリを一覧表示する |
| [x gl repo export](#x-gl-repo-export) | リポジトリの CSV データをエクスポートする |
| [x gl repo create](#x-gl-repo-create) | リポジトリを作成する |
| [x gl repo edit](#x-gl-repo-edit) | リポジトリを設定する |
| [x gl repo cl](#x-gl-repo-cl) | Gitlab からリポジトリをクローンする |
| [x gl repo member](/ja/mod/gl/repo-member.md) | リポジトリのメンバー管理 |
| [x gl repo release](/ja/mod/gl/repo-release.md) | リポジトリのリリース管理 |
| [x gl repo mr](/ja/mod/gl/repo-mr.md) | リポジトリのマージリクエスト管理 |
| [x gl repo hook](/ja/mod/gl/repo-hook.md) | リポジトリのフック管理 |
| [x gl repo rename](#x-gl-repo-rename) | リポジトリの名前を変更する |
| [x gl repo apply](#x-gl-repo-apply) | 設定の宣言でリポジトリを管理する |
| [x gl repo branch](/ja/mod/gl/repo-branch.md) | リポジトリのブランチ管理 |
| [x gl repo info](#x-gl-repo-info) | リポジトリの詳細情報を表示する |
| [x gl repo rm](#x-gl-repo-rm) | リポジトリを削除する |
| [x gl repo tag](/ja/mod/gl/repo-tag.md) | リポジトリのタグ管理 |
| [x gl repo label](/ja/mod/gl/repo-label.md) | リポジトリのラベル管理 |


### x gl repo ls

所有者のリポジトリを一覧表示する


- **使用方法**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 所有者のパス（デフォルトは現在のユーザー） |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--visibility` |  | リポジトリの可視性 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--owned` | ユーザー所有 |
| `--page` | 対象ページ |
| `--per_page` | ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo export

リポジトリの CSV データをエクスポートする


- **使用方法**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーパス（デフォルトは認証済みユーザー） |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--visibility` |  | リポジトリの可視性 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--owned` | ユーザー所有 |


### x gl repo create

リポジトリを作成する


- **使用例**:

現在のユーザー用に公開 &lt;repo_name&gt; リポジトリを作成する

```sh
x gl repo create --visibility public <repo_name>
```

&lt;group_path&gt; グループ用の &lt;repo_name&gt; リポジトリを作成する

```sh
x gl repo create --group <group_path> <repo_name>
```

&lt;group_path&gt; グループ用の &lt;repo_name&gt; リポジトリを作成する

```sh
x gl repo create <group_path>/<repo_name>
```

- **使用方法**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | リポジトリの可視性レベルを表示する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | リポジトリのパス |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | 新しいリポジトリの namespace または .id=Namespace ID |
| `--default_branch` &lt;branch&gt; | プロジェクトのデフォルトブランチ |
| `--tag_list` &lt;tag1,tag2&gt; | プロジェクトのタグ一覧 |
| `--description` &lt;str&gt; | プロジェクトの説明 |
| `--ci_config_path` &lt;path&gt; | CI 設定ファイルへのパス |
| `--initialize_with_readme` &lt;path&gt; | README.md ファイルのみを持つ Git リポジトリを作成するかどうか |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo edit

リポジトリを設定する


- **使用方法**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--visibility` |  | リポジトリの可視性レベルを表示する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | リポジトリのタグ一覧 |
| `--description` | リポジトリの短い説明 |
| `--default_branch` | デフォルトブランチ名 |
| `--name` | リポジトリ名 |
| `-p`, `--path` | このリポジトリのカスタムリポジトリ名 |
| `-ci_config_path` | CI 設定ファイルへのパス |
| `--yes`, `-y` | 削除確認プロンプトを無視する |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo cl

Gitlab からリポジトリをクローンする


- **使用方法**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (デフォルト ownerPath: 現在のユーザー) |
| `#2` | ディレクトリ |


### x gl repo rename

リポジトリの名前を変更する


- **使用方法**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 新しいリポジトリ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | 名前変更確認プロンプトを無視する |


### x gl repo apply

設定の宣言でリポジトリを管理する


- **使用方法**:

```sh
x gl repo apply
```

### x gl repo info

リポジトリの詳細情報を表示する


- **使用方法**:

```sh
x gl repo info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--license` | プロジェクトのライセンス情報を含める |
| `--statistics` | プロジェクトの統計を含める。Reporter 以上のロールのメンバーのみ利用可能 |
| `--with_custom_attributes` | レスポンスにカスタム属性を含める。（管理者のみ） |


### x gl repo rm

リポジトリを削除する


- **使用方法**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yes`, `-y` | 削除確認プロンプトを無視する |
