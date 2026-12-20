---
url: /ja/mod/usb.md
---
# x usb

USB ツール：3 つのモード（x usb、x usb info、x usb ls）、クロスプラットフォーム、TTY カラー出力


::: tip 3 つのモードを備えた USB ツール:
- "x usb"（デフォルト = sum）: 詳細なデバイス情報 + コンパクトなデバイス表
- "x usb info": key:value 形式の詳細な USB デバイス情報

  (名称、ベンダー、シリアル、速度、プロダクト ID、ベンダー ID、デバイスバージョン、位置)
- "x usb ls": コンパクトなデバイス表 (DEVICE, VENDOR, SPEED, SERIAL)

クロスプラットフォーム (macOS/Linux) で TTY カラーに対応。

速度は人間が読みやすいラベルで表示: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2)。
:::


## 使用例

例: USB の完全な概要を表示 (info + ls テーブル)

```sh
x usb
```

例: USB デバイス情報のみを表示

```sh
x usb info
```

例: USB デバイスをコンパクトな表で一覧表示

```sh
x usb ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x usb sum](/ja/mod/usb/sum.md) | USB の完全な概要を表示する (x usb と同等)。 |
| [x usb info](/ja/mod/usb/info.md) | key:value 形式で詳細な USB デバイス情報を表示する。 |
| [x usb ls](/ja/mod/usb/ls.md) | コンパクトな USB デバイス表を表示する。 |
