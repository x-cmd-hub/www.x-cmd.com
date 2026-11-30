---
url: /ja/mod/gl/deploy.md
---
# x gl deploy

デプロイ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl deploy list](#x-gl-deploy-list) | プロジェクトのデプロイを一覧表示する |
| [x gl deploy get](#x-gl-deploy-get) | 特定のデプロイを取得する |
| [x gl deploy add](#x-gl-deploy-add) | デプロイを作成する |
| [x gl deploy edit](#x-gl-deploy-edit) | デプロイを更新する |
| [x gl deploy rm](#x-gl-deploy-rm) | デプロイを削除する |
| [x gl deploy key](#x-gl-deploy-key) | デプロイキーの管理 |


### x gl deploy list

プロジェクトのデプロイを一覧表示する


- **使用方法**:

```sh
x gl deploy list|ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy get

特定のデプロイを取得する


- **使用方法**:

```sh
x gl deploy get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy add

デプロイを作成する


- **使用方法**:

```sh
x gl deploy add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy edit

デプロイを更新する


- **使用方法**:

```sh
x gl deploy edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy rm

デプロイを削除する


- **使用方法**:

```sh
x gl deploy rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy key

デプロイキーの管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl deploy key list](#x-gl-deploy-key-list) | プロジェクトのデプロイキーを一覧表示する |
| [x gl deploy key get](#x-gl-deploy-key-get) | 単一のキーを取得する |
| [x gl deploy key add](#x-gl-deploy-key-add) | デプロイキーを追加する |
| [x gl deploy key edit](#x-gl-deploy-key-edit) | デプロイキーを更新する |
| [x gl deploy key rm](#x-gl-deploy-key-rm) | デプロイキーを削除する |
| [x gl deploy key enable](#x-gl-deploy-key-enable) | デプロイキーを有効にする |


### x gl deploy key list

プロジェクトのデプロイキーを一覧表示する


- **使用方法**:

```sh
x gl deploy key list|ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy key get

単一のキーを取得する


- **使用方法**:

```sh
x gl deploy key get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy key add

デプロイキーを追加する


- **使用方法**:

```sh
x gl deploy key add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy key edit

デプロイキーを更新する


- **使用方法**:

```sh
x gl deploy key edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy key rm

デプロイキーを削除する


- **使用方法**:

```sh
x gl deploy key rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |


### x gl deploy key enable

デプロイキーを有効にする


- **使用方法**:

```sh
x gl deploy key enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトの ID または URL エンコードされたパス |
