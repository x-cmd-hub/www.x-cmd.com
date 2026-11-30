---
url: /ja/mod/termux/sms.md
---
# x termux sms

モバイル SMS の管理。

## 使用例

テキストメッセージを送信する

```sh
x termux sms send -n <telephone number> <content>
```

SMS の内容を読み込んで一覧表示する

```sh
x termux sms ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | テキストメッセージを送信します。 |
| [x termux sms ls](#x-termux-sms-ls) | SMS の内容を読み込んで一覧表示する(デフォルトでは fzf による整形を行います)。 |


### x termux sms send

テキストメッセージを送信します。


- **使用方法**:

```sh
x termux sms send <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | SMS の内容。 |


### x termux sms ls

SMS の内容を読み込んで一覧表示する(デフォルトでは fzf による整形を行います)。


- **使用方法**:

```sh
x termux sms ls
```