---
url: /ja/mod/hw.md
---
# x hw

ハードウェア周辺機器ツール。3 つのモード: x hw（デフォルト = sum）、x hw info、x hw ls、x hw --fresh。クロスプラットフォーム（macOS/Linux）で TTY カラー出力に対応。

## 使用例

例: 周辺機器の完全な概要を表示する（周辺機器 + ネットワーク）

```sh
x hw
```

例: 詳細な周辺機器情報を表示する

```sh
x hw info
```

例: すべての周辺機器をコンパクトなテーブルで一覧表示する

```sh
x hw ls
```

例: キャッシュを強制更新して概要を表示する

```sh
x hw --fresh
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hw sum](/ja/mod/hw/sum.md) | デフォルトのサブコマンド（x hw 単体の実行と同等）。周辺機器の概要テーブルを表示し、その後ネットワークインターフェースのテーブルを表示する。 |
| [x hw info](/ja/mod/hw/info.md) | key:value 形式で詳細な周辺機器情報を表示する。セクション: Bluetooth、Audio、Camera、Card Reader、Battery、Thunderbolt、HID。 |
| [x hw ls](/ja/mod/hw/ls.md) | 列 TYPE、DEVICE、DETAIL のコンパクトなデバイステーブルを表示する。 |
