---
url: /ja/mod/nets.md
---
# x nets

nets は `netstat` コマンドのために設計された拡張モジュールで、ネットワーク統計をより直感的に表示できるようにすることを目指しています。

対話モード、多様な出力形式、柔軟なフィルタリングに対応し、ネットワーク状態の閲覧と分析を大幅に简化します。

## 使用例

対話モードを開始して表示する表を選択する（'x nets view' と同じ）

```sh
x nets
```

すべてのテーブルのデータを更新する

```sh
x nets update
```

'internet' テーブルの情報（TCP/UDP 接続）を表示する

```sh
x nets view internet
```

'route' テーブルの情報を TSV 形式で出力する

```sh
x nets view --tsv route
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x nets view](/ja/mod/nets/view.md) | 指定したテーブルの詳細情報を表示します。対話式選択またはテーブル名の直接指定に対応しています |
| [x nets update](/ja/mod/nets/update.md) | すべてのテーブルのデータを更新する |
| [x nets ls](/ja/mod/nets/ls.md) | 利用可能なすべてのテーブルを一覧表示する |
