---
url: /ja/mod/gh/repo-hook.md
---
# x gh repo hook

リポジトリの Webhook 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | リポジトリの Webhook を一覧表示する |
| [x gh repo hook create](#x-gh-repo-hook-create) | リポジトリの Webhook を作成する |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | リポジトリの Webhook 設定を編集する |
| [x gh repo hook info](#x-gh-repo-hook-info) | リポジトリの Webhook の詳細情報を表示する |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | リポジトリの Webhook を削除する |


### x gh repo hook ls

リポジトリの Webhook を一覧表示する


- **使用方法**:

```sh
x gh repo hook ls
```

### x gh repo hook create

リポジトリの Webhook を作成する



::: tip
イベント: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **使用方法**:

```sh
x gh repo hook create
```

### x gh repo hook edit

リポジトリの Webhook 設定を編集する



::: tip
イベント: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **使用方法**:

```sh
x gh repo hook edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID (`x gh repo hook ls` で取得) |


### x gh repo hook info

リポジトリの Webhook の詳細情報を表示する


- **使用方法**:

```sh
x gh repo hook info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID (`x gh repo hook ls` で取得) |


### x gh repo hook rm

リポジトリの Webhook を削除する


- **使用方法**:

```sh
x gh repo hook rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID (`x gh repo hook ls` で取得) |
