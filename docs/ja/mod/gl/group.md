---
url: /ja/mod/gl/group.md
---
# x gl group

グループ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | すべてのグループを表示する |
| [x gl group info](#x-gl-group-info) | グループの情報を表示する |
| [x gl group create](#x-gl-group-create) | グループを作成する |
| [x gl group edit](#x-gl-group-edit) | グループを更新する |
| [x gl group rm](#x-gl-group-rm) | グループを削除する |
| [x gl group member](#x-gl-group-member) | グループメンバー管理 |
| [x gl group repo](#x-gl-group-repo) | グループのリポジトリ管理 |
| [x gl group mr](#x-gl-group-mr) | グループのマージリクエストを表示する |
| [x gl group variable](#x-gl-group-variable) | グループ変数管理 |


### x gl group ls

すべてのグループを表示する


- **使用方法**:

```sh
x gl group ls
```

### x gl group info

グループの情報を表示する


- **使用方法**:

```sh
x gl group info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; または .id=&lt;group_id&gt; |


### x gl group create

グループを作成する


- **使用方法**:

```sh
x gl group create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | グループ名 |


### x gl group edit

グループを更新する


- **使用方法**:

```sh
x gl group edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; または .id=&lt;group_id&gt; |


### x gl group rm

グループを削除する


- **使用方法**:

```sh
x gl group rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;group_path&gt; または .id=&lt;group_id&gt; |


### x gl group member

グループメンバー管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | グループメンバーを一覧表示する |
| [x gl group member info](#x-gl-group-member-info) | グループメンバーとしてのユーザー情報を表示する |
| [x gl group member add](#x-gl-group-member-add) | グループメンバーを追加する |
| [x gl group member edit](#x-gl-group-member-edit) | グループメンバーを更新する |
| [x gl group member rm](#x-gl-group-member-rm) | グループメンバーを削除する |


### x gl group member ls

グループメンバーを一覧表示する


- **使用方法**:

```sh
x gl group member ls
```

### x gl group member info

グループメンバーとしてのユーザー情報を表示する


- **使用方法**:

```sh
x gl group member info <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

グループメンバーを追加する


- **使用方法**:

```sh
x gl group member add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

グループメンバーを更新する


- **使用方法**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

グループメンバーを削除する


- **使用方法**:

```sh
x gl group member rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

グループのリポジトリ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | すべてのグループを表示する |


### x gl group repo ls

すべてのグループを表示する


- **使用方法**:

```sh
x gl group repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ID またはグループパス |


### x gl group mr

グループのマージリクエストを表示する


- **使用方法**:

```sh
x gl group mr
```

### x gl group variable

グループ変数管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | グループ変数を一覧表示する |
| [x gl group variable info](#x-gl-group-variable-info) | グループ変数の情報を表示する |
| [x gl group variable create](#x-gl-group-variable-create) | グループ変数を作成する |
| [x gl group variable edit](#x-gl-group-variable-edit) | グループ変数を更新する |
| [x gl group variable rm](#x-gl-group-variable-rm) | グループ変数を削除する |


### x gl group variable ls

グループ変数を一覧表示する


- **使用方法**:

```sh
x gl group variable ls
```

### x gl group variable info

グループ変数の情報を表示する


- **使用方法**:

```sh
x gl group variable info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 変数のキー |


### x gl group variable create

グループ変数を作成する


- **使用方法**:

```sh
x gl group variable create
```

### x gl group variable edit

グループ変数を更新する


- **使用方法**:

```sh
x gl group variable edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 変数のキー |


### x gl group variable rm

グループ変数を削除する


- **使用方法**:

```sh
x gl group variable rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 変数のキー |
