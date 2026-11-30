---
url: /ja/mod/clawhub/skill.md
---
# x clawhub skill

スキル管理（検索/取得/公開/削除/移行）

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | 最新のスキル一覧を見る |
| [x clawhub skill search](#x-clawhub-skill-search) | ClawHub スキルマーケットを検索 |
| [x clawhub skill get](#x-clawhub-skill-get) | スキルの詳細を表示 |
| [x clawhub skill versions](#x-clawhub-skill-versions) | スキルの全バージョンを一覧 |
| [x clawhub skill version](#x-clawhub-skill-version) | 特定バージョンの詳細を表示 |
| [x clawhub skill scan](#x-clawhub-skill-scan) | スキルセキュリティスキャンの結果を取得 |
| [x clawhub skill file](#x-clawhub-skill-file) | スキル内のファイルを取得 |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | スキルのモデレーション状態を取得 |
| [x clawhub skill publish](#x-clawhub-skill-publish) | スキルパッケージを公開（ログインが必要） |
| [x clawhub skill delete](#x-clawhub-skill-delete) | スキルの削除/復元（ログインが必要） |
| [x clawhub skill rename](#x-clawhub-skill-rename) | スキル slug の変更（ログインが必要） |
| [x clawhub skill merge](#x-clawhub-skill-merge) | 2 つのスキルの統合（ログインが必要） |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | スキル所有権の移転管理（ログインが必要） |


### x clawhub skill explore

最新のスキル一覧を見る


- **使用方法**:

```sh
x clawhub skill explore [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--limit`, `-n` | 結果の数（1-200、デフォルト: 25） |
| `--sort` | 並び順（デフォルト: newest） |
| `--cursor` | ページングカーソル |
| `--non-suspicious-only` | 審査済みスキルのみを返す |
| `--json` | JSON 形式で出力 |


### x clawhub skill search

ClawHub スキルマーケットを検索


- **使用方法**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索キーワード |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--highlighted-only` | 強調/おすすめされたスキルのみを返す |
| `--non-suspicious-only` | 審査済みスキルのみを返す |


### x clawhub skill get

スキルの詳細を表示


- **使用方法**:

```sh
x clawhub skill get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |


### x clawhub skill versions

スキルの全バージョンを一覧


- **使用方法**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--limit`, `-n` | 1 ページあたりの件数 |
| `--cursor` | ページングカーソル |


### x clawhub skill version

特定バージョンの詳細を表示


- **使用方法**:

```sh
x clawhub skill version <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |
| `#2` | バージョン文字列 |


### x clawhub skill scan

スキルセキュリティスキャンの結果を取得


- **使用方法**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--version` | バージョンを指定 |
| `--tag` | タグを指定 |


### x clawhub skill file

スキル内のファイルを取得


- **使用方法**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--filepath` | ファイルパス |
| `--version` | バージョンを指定 |
| `--tag` | タグを指定 |


### x clawhub skill moderate

スキルのモデレーション状態を取得


- **使用方法**:

```sh
x clawhub skill moderate <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |


### x clawhub skill publish

スキルパッケージを公開（ログインが必要）


- **使用方法**:

```sh
x clawhub skill publish [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--slug` | スキル slug |
| `--version` | バージョン文字列 |
| `--archive` | アーカイブファイルのパス |


### x clawhub skill delete

スキルの削除/復元（ログインが必要）


- **使用方法**:

```sh
x clawhub skill delete|undelete <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキル slug |


### x clawhub skill rename

スキル slug の変更（ログインが必要）


- **使用方法**:

```sh
x clawhub skill rename <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 現在の slug |
| `#2` | 新しい slug |


### x clawhub skill merge

2 つのスキルの統合（ログインが必要）


- **使用方法**:

```sh
x clawhub skill merge <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象スキルの slug |
| `#2` | 元のスキルの slug |


### x clawhub skill transfer

スキル所有権の移転管理（ログインが必要）


- **使用例**:

スキルの移転を開始する

```sh
x clawhub skill transfer init my-skill target-user
```

スキルの移転を受け入れる

```sh
x clawhub skill transfer accept my-skill
```

受信側の移転を表示する

```sh
x clawhub skill transfer incoming
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | スキルの所有権移転を開始する |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | スキルの移転を受け入れる |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | スキルの移転を拒否する |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | スキルの移転を取り消す |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | 受信側の移転を一覧表示する |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | 送信側の移転を一覧表示する |


### x clawhub skill transfer init

スキルの所有権移転を開始する


- **使用方法**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキルの slug |
| `#2` | 移行先のユーザー名 |


### x clawhub skill transfer accept

スキルの移転を受け入れる


- **使用方法**:

```sh
x clawhub skill transfer accept <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキルの slug |


### x clawhub skill transfer reject

スキルの移転を拒否する


- **使用方法**:

```sh
x clawhub skill transfer reject <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキルの slug |


### x clawhub skill transfer cancel

スキルの移転を取り消す


- **使用方法**:

```sh
x clawhub skill transfer cancel <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | スキルの slug |


### x clawhub skill transfer incoming

受信側の移転を一覧表示する


- **使用方法**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

送信側の移転を一覧表示する


- **使用方法**:

```sh
x clawhub skill transfer outgoing
```