---
url: /ja/mod/feishu/group.md
---
# x feishu group

Feishu のグループを一覧表示し、グループ情報とメンバーを取得する

## 使用例

Feishu のグループを一覧表示する

```sh
x feishu group ls
```

指定したグループの情報を取得する

```sh
x feishu group info --chatid <chat_id>
```

グループを JSON 形式で一覧表示する

```sh
x feishu group ls --json
```

指定したグループのメンバーを一覧表示する

```sh
x feishu group member ls --chatid <chat_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | Feishu のグループを一覧表示する |
| [x feishu group info](#x-feishu-group-info) | 指定したグループの基本情報を取得する |
| [x feishu group member](#x-feishu-group-member) | 指定したグループのメンバーを一覧表示する |


### x feishu group ls

Feishu のグループを一覧表示する


- **使用例**:

すべての Feishu グループを一覧表示する

```sh
x feishu group ls
```

グループを JSON 形式で一覧表示する

```sh
x feishu group ls --json
```

作成時刻の昇順で並べ替え

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **使用方法**:

```sh
x feishu group ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--sort` &lt;type&gt; | ソート種別 |
| `--page` &lt;size&gt; | ページサイズ |
| `--json` | JSON 形式で出力する |


### x feishu group info

指定したグループの基本情報を取得する


- **使用例**:

指定したグループの情報を取得する

```sh
x feishu group info --chatid <chat_id>
```

グループ情報を JSON 形式で取得する

```sh
x feishu group info --chatid <chat_id> --json
```

- **使用方法**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | グループの chat_id（`x feishu group ls` で取得可能） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | JSON 形式で出力する |


### x feishu group member

指定したグループのメンバーを一覧表示する


- **使用例**:

指定したグループのメンバーを一覧表示する

```sh
x feishu group member ls --chatid <chat_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | 指定したグループのメンバーを一覧表示する |


### x feishu group member ls

指定したグループのメンバーを一覧表示する


- **使用例**:

指定したグループ chat_id のメンバーを一覧表示する

```sh
x feishu group member ls --chatid <chat_id>
```

グループメンバーを JSON 形式で一覧表示する

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **使用方法**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | グループの chat_id（`x feishu group ls` で取得可能） |
| `--page` &lt;size&gt; |  | ページサイズ (最大 100) |
| `--id-type` &lt;type&gt; |  | メンバー ID の種類 (open_id / union_id / user_id、デフォルトは open_id) |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | JSON 形式で出力する |
