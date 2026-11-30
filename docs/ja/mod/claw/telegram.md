---
url: /ja/mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Telegram のメッセージ検索ツール

## 使用例

シナリオ: chatid mychatid の Telegram チャットにテキストメッセージを送信する

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

シナリオ: chatid mychatid の 100〜200 行目のメッセージをまとめて確認する

```sh
x claw telegram get-msg mychatid 100:200
```

シナリオ: 100 件のメッセージを処理した後、このチャット ID の読み取りオフセットを更新する

```sh
x claw telegram update-offset mychatid 100
```

シナリオ: チャット ID の未読数を取得し、Agent を起動すべきか判断する

```sh
x claw telegram unread-count mychatid
```

シナリオ: 条件付き読み取り — 未読が検出されたときだけメッセージを取得する（has-unread は終了コード 0/1 で判定）

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | 行番号範囲でメッセージを取得する |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | 未読メッセージ数を表示する（数値を stdout に出力） |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | 最近の未読メッセージをすべて表示する |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | 未読メッセージがあるかどうかを確認する。終了コード 0 は「あり」、1 は「なし」を意味する。stdout への出力は行わないため、スクリプトでは if や &&/&#124;&#124; で終了コードを使用してください。 |
| [x claw telegram send](#x-claw-telegram-send) | テキスト/画像/ファイル/動画メッセージを送信する |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | 読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする |


### x claw telegram get-msg

行番号範囲でメッセージを取得する


- **使用方法**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Telegram のチャット ID |
| `#2` | 行番号範囲（例: 100:200）または開始行 |
| `#3` | 終了行番号（任意、開始行と併用します） |


### x claw telegram unread-count

未読メッセージ数を表示する（数値を stdout に出力）


- **使用方法**:

```sh
x claw telegram unread-count <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Telegram のチャット ID |


### x claw telegram recent-msg

最近の未読メッセージをすべて表示する


- **使用方法**:

```sh
x claw telegram recent-msg <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Telegram のチャット ID |


### x claw telegram has-unread

未読メッセージがあるかどうかを確認する。終了コード 0 は「あり」、1 は「なし」を意味する。stdout への出力は行わないため、スクリプトでは if や &&/&#124;&#124; で終了コードを使用してください。


- **使用例**:

シナリオ: ポーリングし、未読があるときだけ読み取って空の実行を避ける

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **使用方法**:

```sh
x claw telegram has-unread <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Telegram のチャット ID |


### x claw telegram send

テキスト/画像/ファイル/動画メッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

指定したチャットに画像メッセージを送信する

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

指定したチャットにファイルを送信する

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

指定したチャットに動画メッセージを送信する

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | 指定したチャットにテキストメッセージを送信する |
| [x claw telegram send --image](#x-claw-telegram-send-image) | 指定したチャットに画像メッセージを送信する |
| [x claw telegram send --file](#x-claw-telegram-send-file) | 指定したチャットにファイルを送信する |
| [x claw telegram send --video](#x-claw-telegram-send-video) | 指定したチャットに動画メッセージを送信する |


### x claw telegram send --text

指定したチャットにテキストメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **使用方法**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | テキストメッセージの内容 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram のチャット ID |


### x claw telegram send --image

指定したチャットに画像メッセージを送信する


- **使用例**:

指定したチャットに画像メッセージを送信する

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **使用方法**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 画像ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram のチャット ID |


### x claw telegram send --file

指定したチャットにファイルを送信する


- **使用例**:

指定したチャットにファイルを送信する

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **使用方法**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram のチャット ID |


### x claw telegram send --video

指定したチャットに動画メッセージを送信する


- **使用例**:

指定したチャットに動画メッセージを送信する

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **使用方法**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 動画ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram のチャット ID |


### x claw telegram update-offset

読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする


- **使用例**:

シナリオ: チャット ID の先頭 100 件のメッセージを既読にする; 次回は 101 から開始する

```sh
x claw telegram update-offset mychatid 100
```

- **使用方法**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Telegram のチャット ID |
| `#2` | オフセットを更新する行番号 |
