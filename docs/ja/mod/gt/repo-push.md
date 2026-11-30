---
url: /ja/mod/gt/repo-push.md
---
# x gt repo push

リポジトリの push ルール管理

## 使用例

メール接尾辞が '@x-cmd.com' のみを許可する push ルールを設定して有効にします

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | リポジトリの push ルールを設定 |
| [x gt repo push info](#x-gt-repo-push-info) | リポジトリの push ルール情報を取得 |


### x gt repo push set

リポジトリの push ルールを設定


- **使用例**:

メール接尾辞が '@x-cmd.com' のみを許可する push ルールを設定して有効にします

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **使用方法**:

```sh
x gt repo push set [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | push のメール接尾辞を設定 |
| `--commit_message_regex` &lt;regex&gt; | コミットメッセージの正規表現を設定 |
| `--max_file_size` &lt;size&gt; | 単一ファイルのサイズを制限（MB, &lt;=100MB） |
| `--restrict_push_own_commit` | 所有者のメールアドレスで自分のコミットのみ push する |
| `--restrict_author_email_suffix` | 指定したメール接尾辞の push のみを有効化 |
| `--restrict_commit_message` | コミットメッセージの正規表現チェックを有効化 |
| `--restrict_file_size` | 単一ファイルのサイズチェックを有効化 |
| `--except_manager` | リポジトリ管理者がすべてのチェックを無視するようにする |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo push info

リポジトリの push ルール情報を取得


- **使用方法**:

```sh
x gt repo push info [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |
