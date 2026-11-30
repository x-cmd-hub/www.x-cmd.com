---
url: /ja/mod/gh/secret.md
---
# x gh secret

GitHub Secret 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | シークレットを一覧表示 |
| [x gh secret set](#x-gh-secret-set) | シークレットを作成または更新 |
| [x gh secret rm](#x-gh-secret-rm) | シークレットを削除 |


### x gh secret ls

シークレットを一覧表示


- **使用例**:

x-cmd 組織のシークレットを一覧表示

```sh
x gh secret ls --org x-cmd
```

- **使用方法**:

```sh
x gh secret ls
```

### x gh secret set

シークレットを作成または更新


- **使用例**:

&lt;org_name&gt; 組織の action シークレットを作成または更新

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

&lt;owner/repo&gt; リポジトリの action シークレットを作成または更新

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

".env" ファイルからインポートした複数のシークレットを &lt;owner/repo&gt; リポジトリの action シークレットに設定

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **使用方法**:

```sh
x gh secret set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象のシークレット。&lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

シークレットを削除


- **使用方法**:

```sh
x gh secret rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | シークレット名 |
