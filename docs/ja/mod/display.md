---
url: /ja/mod/display.md
---
# x display

4 つのモードを持つディスプレイツール:
- "x display"（デフォルト = sum）: 詳細なディスプレイ情報 + コンパクトなディスプレイ一覧
- "x display info": key:value 形式の詳細なディスプレイ属性

  （名前、種類、解像度、更新レート、接続、シリアル番号、製品/ベンダー ID）
- "x display ls": コンパクトな表（DISPLAY、TYPE、RESOLUTION、REFRESH、CONNECTION）
- "x display stat": リアルタイムのディスプレイ状態（明るさ）

クロスプラットフォーム（macOS/Linux/Windows）、TTY のカラー出力に対応。

データソース:

  macOS — system_profiler SPDisplaysDataType（テキスト + JSON）

  Linux — xrandr（/sys/class/drm をフォールバックに使用）

  Windows — wmic Win32_DesktopMonitor

## 使用例

例：完全なディスプレイ概要を表示（info + ls テーブル）

```sh
x display
```

例：ディスプレイの詳細のみ表示

```sh
x display info
```

例：キャッシュを強制的に更新し、ディスプレイ情報を再取得

```sh
x display info --fresh
```

例：コンパクトな表でディスプレイを一覧表示

```sh
x display ls
```

例：リアルタイムの明るさの状態を表示

```sh
x display stat
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x display sum](/ja/mod/display/sum.md) | 完全な概要を表示（x display と同じ）。 |
| [x display info](/ja/mod/display/info.md) | 詳細なディスプレイ属性を key:value 形式で表示する。 |
| [x display ls](/ja/mod/display/ls.md) | コンパクトなディスプレイ表を表示する。 |
| [x display stat](/ja/mod/display/stat.md) | リアルタイムのディスプレイ状態を表示する。 |
