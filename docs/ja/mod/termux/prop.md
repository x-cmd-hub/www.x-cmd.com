---
url: /ja/mod/termux/prop.md
---
# x termux prop

Termux の詳細なシステムプロパティ情報（ほぼ千項目）を出力します。getprop コマンドの出力を整形して表示します。

## 使用例

Termux プロパティ情報を表示します。x termux pp ls と同じです

```sh
x termux pp
```

Termux のすべてのプロパティ情報を出力し、grep で特定のプロパティを絞り込みます。

```sh
x termux pp | grep <property>
```

Termux のすべてのプロパティ情報を出力し、正規表現で "sms" で始まるプロパティを絞り込みます。x termux pp ls ^sms と同じです

```sh
x termux pp ^sms
```

Termux のすべてのプロパティ情報を JSON 形式で出力し、正規表現で "sms" で始まるプロパティを絞り込みます。x termux pp ls -j ^sms と同じです

```sh
x termux pp -j ^sms
```

指定した Termux プロパティ情報を取得します - gsm.sim.operator.alpha。getprop gsm.sim.operator.alpha と同じです

```sh
x termux pp get gsm.sim.operator.alpha
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Termux のすべてのプロパティ情報を出力します。x termux pp のデフォルトのサブコマンドです。 |
| [x termux prop get](#x-termux-prop-get) | 指定した Termux プロパティ情報を取得します。getprop コマンドと同じです。ユーザーは直接 getprop コマンドを呼び出した方が便利です。 |


### x termux prop ls

Termux のすべてのプロパティ情報を出力します。x termux pp のデフォルトのサブコマンドです。


- **使用例**:

Termux のすべてのプロパティ情報を JSON 形式で出力します。

```sh
x termux pp ls -j
```

- **使用方法**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Termux プロパティ情報を絞り込む正規表現。 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-j`, `--json` | Termux のすべてのプロパティ情報を JSON 形式で出力します。 |
| `-y`, `--yml` | Termux のすべてのプロパティ情報を YAML 形式で出力します。 |


### x termux prop get

指定した Termux プロパティ情報を取得します。getprop コマンドと同じです。ユーザーは直接 getprop コマンドを呼び出した方が便利です。


- **使用方法**:

```sh
x termux prop|pp get
```