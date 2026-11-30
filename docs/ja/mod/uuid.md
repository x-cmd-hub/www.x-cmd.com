---
url: /ja/mod/uuid.md
---
# x uuid

UUID（Universally Unique Identifier）を生成します。UUIDv4 と UUIDv7 の形式に対応しています。 UUIDv7 は時間順（RFC 9562, 2024）で、自然な並べ替えが可能で、UUIDv4 よりデータベースインデックスの局所性も良好です。


::: tip
このモジュールは `x rand uuid` から分離されました（v0.8.13 以降）。現在 `x rand uuid` は `x uuid` を参照します
:::

::: tip
より強いランダム性と時刻の秘匿には v4（`x uuid get`）を使用してください。ログやソートなど順序が重要な場面では v7 が適しています
:::


## 使用例

例: UUID を生成する

```sh
x uuid
```

例: UUID を生成する（まずシステムコマンドを使用し、なければ pv4 にフォールバック）

```sh
x uuid get
```

例: UUIDv7 を生成する（システムの UUID ランダムビットと現在の v7 タイムスタンプを使用）

```sh
x uuid v7
```

例: UUIDv4 を生成する（まずシステムコマンドを使用し、なければ urandom にフォールバック）

```sh
x uuid v4
```

例: UUIDv7 からミリ秒単位のタイムスタンプを取り出す

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x uuid get](/ja/mod/uuid/get.md) | UUID を生成する（まずシステムの uuid/uuidgen コマンドを使用し、なければ pv4 にフォールバック） |
| [x uuid v4](/ja/mod/uuid/v4.md) | UUIDv4 を生成する（まずシステムコマンドを使用し、なければ urandom による純生成にフォールバック） |
| [x uuid pv4](/ja/mod/uuid/pv4.md) | 純 UUIDv4 生成（/dev/urandom を使用し、システムの uuid/uuidgen には依存しない） |
| [x uuid v7](/ja/mod/uuid/v7.md) | UUIDv7 を生成する（RFC 9562 の時間順形式）。

システムの UUID ランダムソース（/proc/sys/kernel/random/uuid または uuid/uuidgen コマンド）のランダムビットを、現在の v7 タイムスタンプと組み合わせる；

システムに UUID ランダムソースがない場合は、純 UUIDv7（pv7）生成にフォールバック。 |
| [x uuid pv7](/ja/mod/uuid/pv7.md) | 純 UUIDv7 生成（/dev/urandom を使用し、システムの uuid/uuidgen には依存しない） |
| [x uuid parsev7](/ja/mod/uuid/parsev7.md) | UUIDv7 文字列に埋め込まれたミリ秒単位の Unix タイムスタンプを取り出す |
