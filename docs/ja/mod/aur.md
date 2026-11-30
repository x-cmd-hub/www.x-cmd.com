---
url: /ja/mod/aur.md
---
# x aur

`x aur` は Arch Linux ユーザー向けに設計された AUR ヘルパーです。fzf と連携しスムーズな対話型 UI を提供し、パッケージを直感的に絞り込み選択できます。

さらに、人気パッケージのランキングの表示 (top) やパッケージの人気度の分析 (stat) にも対応しており、AUR にある高品質で人気の高いアプリケーションをすばやく見つけられます。

## 使用例

fzf を使ってパッケージリスト対話的に検索・表示する（'x aur fz' と同等）

```sh
x aur
```

'x-cmd' パッケージの詳細を表示する

```sh
x aur info x-cmd
```

AUR で最も人気のある上位 200 個のアプリケーションを表示する

```sh
x aur top 200
```

パッケージを TSV (タブ区切り値) 形式で一覧表示する

```sh
x aur ls --csv
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x aur fz](/ja/mod/aur/fz.md) | fzf を使ってパッケージリスト対話的に検索・表示する |
| [x aur info](/ja/mod/aur/info.md) | パッケージの詳細情報を表示する |
| [x aur ls](/ja/mod/aur/ls.md) | パッケージの一覧を表示する |
| [x aur top](/ja/mod/aur/top.md) | 最も人気の高いパッケージを一覧表示する (デフォルトで 1000 件表示) |
| [x aur update](/ja/mod/aur/update.md) | AUR パッケージリストを更新する |
| [x aur stat](/ja/mod/aur/stat.md) | AUR パッケージの人気度分布を区間ごとに解析・表示します。最も高い人気度の値と各区間内のパッケージ数が含まれます |
