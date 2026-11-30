---
url: /ja/mod/hub/site.md
---
# x hub site

AI サイト — Skill テンプレート照会、AI 生成ウェブページの作成と管理


::: tip Hub Site Phase 2 は Page→Entry（増分追記）モデルを使用します: テンプレート（HTML/CSS）+ データ（Entry 配列）+ 画像。
AI Agent の典型的なワークフロー:
1. `x hub site skill ls` を実行して利用可能な Skill テンプレートを取得する
2. `x hub site skill info <skillId>` を実行して Skill のプロンプト（content）、entrySchema、サンプル HTML の URL を取得する
3. Skill のプロンプトに基づいて単一ファイルの HTML ページ（または index.html を含む ZIP）を生成する
4. （任意）pageSchema に従って templateSchema の JSON を構築し、`--data` で渡す
5. `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` を実行して Page を作成する
6. 出力から Share URL を読み取り、ユーザーに提示する
7. 以降、内容の追記は `x hub site entry add`、画像のアップロードは `x hub site media upload`、テンプレートの差し替えは `x hub site template update`



注意:
- テンプレート/画像ファイルは 1 つあたり最大 5MB、Entry の JSON は 256KB、ZIP 共有パッケージは 50MB まで
- レート制限: create page は 10/min、Entry/メディア操作は 20/min、テンプレート差し替えは 5/min
- Entry のシステムフィールド（entryId/createdAt/updatedAt）はサーバー側で生成され、渡しても無視される
- テンプレートファイル名はフラットである必要があり、`/`、`\`、`..` は使用不可
:::

::: tip ZIP ファイルの要件: ZIP をアップロードする場合、index.html をエントリページとして含む必要があります。
単一 HTML ファイルは ZIP にせず、そのまま直接アップロードできます。
:::

::: tip `site create` と `site template update` の `--data` パラメータは、ページテンプレートのメタデータを表す templateSchema
（JSON 文字列）として機能します。省略可能です。Entry のフィールドは `site entry add --field key=value` で渡し、

Skill の entrySchema に従う必要があります。
:::


## 使用例

利用可能なすべての Skill テンプレートを一覧表示する

```sh
x hub site skill ls
```

Skill &lt;skillId&gt; の詳細を表示する（プロンプトとスキーマを含む）

```sh
x hub site skill info <skillId>
```

Skill テンプレートを使ってサイト（Page）を作成し、HTML/ZIP ファイルをアップロードする

```sh
x hub site create --skill <skillId> --title <title> <file>
```

すべてのサイトを一覧表示する

```sh
x hub site ls
```

サイトの詳細とエントリ数を表示する

```sh
x hub site info <siteId>
```

サイト &lt;siteId&gt; に Entry を追加する

```sh
x hub site entry add <siteId> --field text=<hello>
```

サイト &lt;siteId&gt; のすべての Entry を一覧表示する

```sh
x hub site entry ls <siteId>
```

画像をアップロードし、Entry で参照できる相対パスを返す

```sh
x hub site media upload <siteId> <image>
```

サイトのテンプレートファイルを置き換える（すべての Entry データを保持）

```sh
x hub site template update <siteId> <file>
```

サイト &lt;siteId&gt; を削除する

```sh
x hub site rm <siteId>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | 利用可能な Skill テンプレートを照会する。Skill はある種類のページに対する AI プロンプト（content）、

ページ schema（pageSchema）、エントリ schema（entrySchema）を定義する。代表的な Skill には日記、

履歴書、ポートフォリオなどがある。Page を作成する前に Skill を選ぶ必要がある。 |
| [x hub site create](#x-hub-site-create) | AI が生成した HTML/ZIP テンプレートファイルをアップロードし、共有リンクを生成して Page を作成します。

まず `x hub site skill ls/info` で Skill テンプレートを選択する必要があります。

成功すると Page ID と共有 URL が返されます。作成後は `site entry add` でデータを追加できます。 |
| [x hub site ls](#x-hub-site-ls) | 現在のユーザーのすべての Page を、ID・タイトル・Skill・共有 URL・最終更新時刻とともに一覧表示する |
| [x hub site info](#x-hub-site-info) | サイトの詳細を表示する。返されるもの:
- 基本情報（ID、タイトル、Skill、共有 URL）
- templateSchema: ページテンプレートの設定（作成時に指定した場合のみ表示される）
- entryCount: Page 内の Entry の総数
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | サイトを削除します。論理削除で、共有リンクは直ちに無効になります。この操作は元に戻せません。 |
| [x hub site template](#x-hub-site-template) | Page のテンプレートファイル（HTML/CSS など）を管理する。テンプレートを置き換えても既存の Entry には影響しない。 |
| [x hub site entry](#x-hub-site-entry) | Page の Entry（増分データレコード）を管理する。各 Entry は Skill の entrySchema に従い、

Skill のコアフィールド（text、mood、images など）とカスタムフィールドを持つ。システムフィールド entryId/createdAt/updatedAt はサーバー側で生成される。 |
| [x hub site media](#x-hub-site-media) | Page の画像リソースを管理する。アップロードした画像は相対パスを返し、Entry の images フィールドやテンプレートから参照できる。

jpeg/png/gif/webp のみ許可（SVG は XSS リスクのためブロック）。 |


### x hub site skill

利用可能な Skill テンプレートを照会する。Skill はある種類のページに対する AI プロンプト（content）、

ページ schema（pageSchema）、エントリ schema（entrySchema）を定義する。代表的な Skill には日記、

履歴書、ポートフォリオなどがある。Page を作成する前に Skill を選ぶ必要がある。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | 利用可能なすべての Skill テンプレートを、ID・名前・説明・カテゴリとともに一覧表示する |
| [x hub site skill info](#x-hub-site-skill-info) | Skill の詳細を表示する。返されるもの:
- content: ページ生成を誘導する AI プロンプト
- schema: pageSchema（ページ設定）と entrySchema（required、systemFields、properties を含む Entry フィールド制約）を含む
- exampleHtmlUrl: スタイル参考用のサンプル HTML URL |


### x hub site skill ls

利用可能なすべての Skill テンプレートを、ID・名前・説明・カテゴリとともに一覧表示する


- **使用例**:

利用可能なすべての Skill テンプレートを一覧表示する

```sh
x hub site skill ls
```

すべての Skill テンプレートを JSON 形式で一覧表示する

```sh
x hub site skill ls --json
```

- **使用方法**:

```sh
x hub site skill ls
```

### x hub site skill info

Skill の詳細を表示する。返されるもの:
- content: ページ生成を誘導する AI プロンプト
- schema: pageSchema（ページ設定）と entrySchema（required、systemFields、properties を含む Entry フィールド制約）を含む
- exampleHtmlUrl: スタイル参考用のサンプル HTML URL


- **使用例**:

Skill &lt;skillId&gt; の詳細を表示する（AI プロンプトとスキーマを含む）

```sh
x hub site skill info <skillId>
```

- **使用方法**:

```sh
x hub site skill info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Skill ID（skill ls から） |


### x hub site create

AI が生成した HTML/ZIP テンプレートファイルをアップロードし、共有リンクを生成して Page を作成します。

まず `x hub site skill ls/info` で Skill テンプレートを選択する必要があります。

成功すると Page ID と共有 URL が返されます。作成後は `site entry add` でデータを追加できます。


- **使用例**:

Skill テンプレートを使って Page を作成し、テンプレートファイルをアップロードする

```sh
x hub site create --skill <skillId> --title <title> <file>
```

templateSchema を指定して Page を作成する

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **使用方法**:

```sh
x hub site create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ローカル HTML または ZIP ファイルのパス。HTML は直接アップロードでき、複数のファイルは ZIP にまとめる必要があります（index.html を含むこと）。最大 5MB。 |


### x hub site ls

現在のユーザーのすべての Page を、ID・タイトル・Skill・共有 URL・最終更新時刻とともに一覧表示する


- **使用例**:

すべてのサイトを一覧表示する

```sh
x hub site ls
```

すべてのサイトを JSON 形式で一覧表示する

```sh
x hub site ls --json
```

- **使用方法**:

```sh
x hub site ls|list
```

### x hub site info

サイトの詳細を表示する。返されるもの:
- 基本情報（ID、タイトル、Skill、共有 URL）
- templateSchema: ページテンプレートの設定（作成時に指定した場合のみ表示される）
- entryCount: Page 内の Entry の総数
- createdAt / updatedAt


- **使用例**:

サイトの詳細とエントリ数を表示する

```sh
x hub site info <siteId>
```

- **使用方法**:

```sh
x hub site info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID（`x hub site ls` から） |


### x hub site rm

サイトを削除します。論理削除で、共有リンクは直ちに無効になります。この操作は元に戻せません。


- **使用例**:

サイト &lt;siteId&gt; を削除する

```sh
x hub site rm <siteId>
```

- **使用方法**:

```sh
x hub site rm|delete <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |


### x hub site template

Page のテンプレートファイル（HTML/CSS など）を管理する。テンプレートを置き換えても既存の Entry には影響しない。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Page のテンプレートファイルを置き換える（すべての Entry データを保持）。更新した templateSchema を併せて指定できる。

FormData のフィールド名はテンプレートファイル名（index.html、style.css など）になる。パス区切り文字は使用不可。 |


### x hub site template update

Page のテンプレートファイルを置き換える（すべての Entry データを保持）。更新した templateSchema を併せて指定できる。

FormData のフィールド名はテンプレートファイル名（index.html、style.css など）になる。パス区切り文字は使用不可。


- **使用例**:

サイトのテンプレートを置き換える（Entry は保持）

```sh
x hub site template update <siteId> <file>
```

テンプレートを置き換え templateSchema を更新する

```sh
x hub site template update --data <json> <siteId> <file>
```

- **使用方法**:

```sh
x hub site template update <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |
| `#2` | 新しい HTML/ZIP テンプレートファイルのパス（index.html 必須）。最大 5MB。 |


### x hub site entry

Page の Entry（増分データレコード）を管理する。各 Entry は Skill の entrySchema に従い、

Skill のコアフィールド（text、mood、images など）とカスタムフィールドを持つ。システムフィールド entryId/createdAt/updatedAt はサーバー側で生成される。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Page に Entry を追加する。フィールドは `--field key=value` で渡す（繰り返し指定可）。

フィールドは Skill の entrySchema に従う必要がある。 |
| [x hub site entry ls](#x-hub-site-entry-ls) | Page のすべての Entry を一覧表示する（createdAt の新しい順） |
| [x hub site entry update](#x-hub-site-entry-update) | Entry を部分的に更新する（元レコードとマージされる）。システムフィールド（entryId/createdAt）は上書きできず、updatedAt が自動更新される。 |
| [x hub site entry rm](#x-hub-site-entry-rm) | Entry を削除する |


### x hub site entry add

Page に Entry を追加する。フィールドは `--field key=value` で渡す（繰り返し指定可）。

フィールドは Skill の entrySchema に従う必要がある。


- **使用例**:

text=hello の Entry を追加する

```sh
x hub site entry add <siteId> --field text=hello
```

複数のフィールドを持つ Entry を追加する

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **使用方法**:

```sh
x hub site entry add|create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |


### x hub site entry ls

Page のすべての Entry を一覧表示する（createdAt の新しい順）


- **使用例**:

サイトのすべての Entry を一覧表示する

```sh
x hub site entry ls <siteId>
```

Entry を JSON 形式で一覧表示する

```sh
x hub site entry ls --json <siteId>
```

- **使用方法**:

```sh
x hub site entry ls|list <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |


### x hub site entry update

Entry を部分的に更新する（元レコードとマージされる）。システムフィールド（entryId/createdAt）は上書きできず、updatedAt が自動更新される。


- **使用例**:

指定した Entry の mood フィールドを更新する

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **使用方法**:

```sh
x hub site entry update <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |
| `#2` | Entry ID |


### x hub site entry rm

Entry を削除する


- **使用例**:

指定した Entry を削除する

```sh
x hub site entry rm <siteId> <entryId>
```

- **使用方法**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |
| `#2` | Entry ID |


### x hub site media

Page の画像リソースを管理する。アップロードした画像は相対パスを返し、Entry の images フィールドやテンプレートから参照できる。

jpeg/png/gif/webp のみ許可（SVG は XSS リスクのためブロック）。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | 画像を Page にアップロードし、imageId と相対パスを返す |


### x hub site media upload

画像を Page にアップロードし、imageId と相対パスを返す


- **使用例**:

画像をアップロードして相対パスを取得する

```sh
x hub site media upload <siteId> <image>
```

- **使用方法**:

```sh
x hub site media upload|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | サイト ID |
| `#2` | ローカル画像ファイルのパス（jpeg/png/gif/webp）、最大 5MB |
