---
url: /ja/mod/claw/qywx.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> qywx

Qywx（企業微信）のメッセージ検索ツール

## 使用例

シナリオ: chatid mychatid の WeCom チャットにテキストメッセージを送信する

```sh
x claw qywx send --chatid mychatid --text 'hello'
```

シナリオ: chatid mychatid の 100〜200 行目のメッセージをまとめて確認する

```sh
x claw qywx get-msg mychatid 100:200
```

シナリオ: 100 件のメッセージを処理した後、このチャット ID の読み取りオフセットを更新する

```sh
x claw qywx update-offset mychatid 100
```

シナリオ: チャット ID の未読数を取得し、Agent を起動すべきか判断する

```sh
x claw qywx unread-count mychatid
```

シナリオ: 条件付き読み取り — 未読が検出されたときだけメッセージを取得する（has-unread は終了コード 0/1 を使う）

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw qywx get-msg](#x-claw-qywx-get-msg) | 行番号範囲でメッセージを取得する |
| [x claw qywx unread-count](#x-claw-qywx-unread-count) | 未読メッセージ数を表示する（数値を stdout に出力） |
| [x claw qywx recent-msg](#x-claw-qywx-recent-msg) | 最近の未読メッセージをすべて表示する |
| [x claw qywx has-unread](#x-claw-qywx-has-unread) | 未読メッセージがあるかどうかを確認する。終了コード 0 はあり、1 はなしを意味する。stdout への出力はないため、スクリプトでは if や &&/&#124;&#124; で終了コードを処理する。 |
| [x claw qywx send](#x-claw-qywx-send) | テキスト/画像/ファイルメッセージを送信する |
| [x claw qywx update-offset](#x-claw-qywx-update-offset) | 読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする |


### x claw qywx get-msg

行番号範囲でメッセージを取得する


- **使用方法**:

```sh
x claw qywx get-msg <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | WeCom の chatid |
| `#2` | 行番号範囲（例: 100:200）または開始行番号 |
| `#3` | 終了行番号（任意、開始行番号と併用） |


### x claw qywx unread-count

未読メッセージ数を表示する（数値を stdout に出力）


- **使用方法**:

```sh
x claw qywx unread-count <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | WeCom の chatid |


### x claw qywx recent-msg

最近の未読メッセージをすべて表示する


- **使用方法**:

```sh
x claw qywx recent-msg <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | WeCom の chatid |


### x claw qywx has-unread

未読メッセージがあるかどうかを確認する。終了コード 0 はあり、1 はなしを意味する。stdout への出力はないため、スクリプトでは if や &&/&#124;&#124; で終了コードを処理する。


- **使用例**:

シナリオ: 未読がある場合のみポーリングして読み取り、空の実行を避ける

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

- **使用方法**:

```sh
x claw qywx has-unread <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | WeCom の chatid |


### x claw qywx send

テキスト/画像/ファイルメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

指定したチャットに画像メッセージを送信する

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

指定したチャットにファイルを送信する

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x claw qywx send --text](#x-claw-qywx-send-text) | 指定したチャットにテキストメッセージを送信する |
| [x claw qywx send --image](#x-claw-qywx-send-image) | 指定したチャットに画像メッセージを送信する |
| [x claw qywx send --file](#x-claw-qywx-send-file) | 指定したチャットにファイルを送信する |


### x claw qywx send --text

指定したチャットにテキストメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

- **使用方法**:

```sh
x claw qywx send --text [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | テキストメッセージの内容 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | WeCom の chatid |


### x claw qywx send --image

指定したチャットに画像メッセージを送信する


- **使用例**:

指定したチャットに画像メッセージを送信する

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

- **使用方法**:

```sh
x claw qywx send --image [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 画像ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | WeCom の chatid |


### x claw qywx send --file

指定したチャットにファイルを送信する


- **使用例**:

指定したチャットにファイルを送信する

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **使用方法**:

```sh
x claw qywx send --file [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | WeCom の chatid |


### x claw qywx update-offset

読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする


- **使用例**:

シナリオ: チャット ID の最初の 100 メッセージを既読にする；次回は 101 から開始する

```sh
x claw qywx update-offset mychatid 100
```

- **使用方法**:

```sh
x claw qywx update-offset <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | WeCom の chatid |
| `#2` | オフセットを更新する先の行番号 |
