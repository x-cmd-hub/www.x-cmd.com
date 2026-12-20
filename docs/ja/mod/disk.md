---
url: /ja/mod/disk.md
---
# x disk

ディスクツール：デバイス管理とマウント/アンマウント、プラットフォーム統一の出力、TTY カラー出力と --tsv 機械可読出力


::: tip デバイス管理とマウント/アンマウント操作を備えたディスクツール
TTY カラー出力と stat の --tsv 出力に対応したクロスプラットフォーム。
:::


## 使用例

例: ディスクの完全な概要を表示 (info + stat テーブル)

```sh
x disk
```

例: ディスクのハードウェア情報のみを表示

```sh
x disk info
```

例: ディスクの基本情報を表示

```sh
x disk info --simple
```

例: キャッシュを強制更新し、ディスク情報を再取得

```sh
x disk info --fresh
```

例: ファイルシステムの使用率テーブルを表示

```sh
x disk stat
```

例: TSV 形式で出力（スクリプト向け）

```sh
x disk stat --tsv
```

例: ディスクとパーティションを一覧表示

```sh
x disk ls
```

例: すべてのリムーバブルディスクを取り出し

```sh
x disk eject
```

例: 指定したディスクデバイスを取り出し

```sh
x disk eject /dev/disk3
```

例: デバイスをマウントポイントにマウント

```sh
x disk mount /dev/sdb1 /mnt/usb
```

例: オプション付きでデバイスをマウント

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

例: マウント済みファイルシステムをアンマウント

```sh
x disk umount /mnt/usb
```

例: 遅延アンマウント（使用中でも実行）

```sh
x disk umount --lazy /mnt/usb
```

例: 読み取り専用で再マウント

```sh
x disk remount /mnt/usb ro
```

例: 読み書き可能で再マウント

```sh
x disk remount /mnt/usb rw
```

例: 利用可能なすべてのデバイスとマウント状態を一覧表示

```sh
x disk device ls
```

例: デバイスの詳細情報を表示

```sh
x disk device info /dev/sdb
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x disk sum](/ja/mod/disk/sum.md) | 物理ディスクのハードウェア情報を表示した後、ファイルシステムの使用率テーブルを表示します（"x disk" を引数なしで実行するのと同じ） |
| [x disk info](/ja/mod/disk/info.md) | ディスク/ボリュームの静的なハードウェア情報のみを表示します — 使用率統計は含まれません。 |
| [x disk stat](/ja/mod/disk/stat.md) | ファイルシステムの使用率を物理ディスクごとにグループ化したコンパクトなテーブル形式で表示します。 |
| [x disk ls](/ja/mod/disk/ls.md) | ディスクとパーティションのコンパクトな一覧表を表示します。 |
| [x disk eject](/ja/mod/disk/eject.md) | リムーバブルメディア（USBドライブ、光学ディスクなど）を取り出します。 |
| [x disk mount](/ja/mod/disk/mount.md) | デバイスをマウントポイントディレクトリにマウントします。 |
| [x disk umount](/ja/mod/disk/umount.md) | マウントされているファイルシステムをアンマウントします。 |
| [x disk remount](/ja/mod/disk/remount.md) | ファイルシステムを別のオプションで再マウントします。 |
| [x disk device](/ja/mod/disk/device.md) | 利用可能なブロックデバイスを一覧表示または確認します。 |
