---
url: /ja/mod/claw/feishu.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> feishu

Feishu のメッセージ検索ツール

## 使用例

シナリオ: chatid mychatid の Feishu チャットにテキストメッセージを送信する

```sh
x claw feishu send --chatid mychatid --text 'hello'
```

シナリオ: chatid mychatid の 100〜200 行目のメッセージをまとめて確認する

```sh
x claw feishu get-msg mychatid 100:200
```

シナリオ: 100 件のメッセージを処理した後、このチャット ID の読み取りオフセットを更新する

```sh
x claw feishu update-offset mychatid 100
```

シナリオ: チャット ID の未読数を取得し、Agent を起動すべきか判断する

```sh
x claw feishu unread-count mychatid
```

シナリオ: 条件付き読み取り — 未読が検出されたときだけメッセージを取得する（has-unread は終了コード 0/1 を使う）

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw feishu get-msg](#x-claw-feishu-get-msg) | 行番号範囲でメッセージを取得する |
| [x claw feishu unread-count](#x-claw-feishu-unread-count) | 未読メッセージ数を表示する（数値を stdout に出力） |
| [x claw feishu recent-msg](#x-claw-feishu-recent-msg) | 最近の未読メッセージをすべて表示する |
| [x claw feishu has-unread](#x-claw-feishu-has-unread) | 未読メッセージがあるかどうかを確認する。終了コード 0 はあり、1 はなしを意味する。stdout への出力はないため、スクリプトでは if や &&/&#124;&#124; で終了コードを処理する。 |
| [x claw feishu send](#x-claw-feishu-send) | テキスト/画像/ファイルメッセージを送信する |
| [x claw feishu update-offset](#x-claw-feishu-update-offset) | 読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする |


### x claw feishu get-msg

行番号範囲でメッセージを取得する


- **使用方法**:

```sh
x claw feishu get-msg <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Feishu の chatid |
| `#2` | 行番号範囲（例: 100:200）または開始行番号 |
| `#3` | 終了行番号（任意、開始行番号と併用） |


### x claw feishu unread-count

未読メッセージ数を表示する（数値を stdout に出力）


- **使用方法**:

```sh
x claw feishu unread-count <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Feishu の chatid |


### x claw feishu recent-msg

最近の未読メッセージをすべて表示する


- **使用方法**:

```sh
x claw feishu recent-msg <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Feishu の chatid |


### x claw feishu has-unread

未読メッセージがあるかどうかを確認する。終了コード 0 はあり、1 はなしを意味する。stdout への出力はないため、スクリプトでは if や &&/&#124;&#124; で終了コードを処理する。


- **使用例**:

シナリオ: 未読がある場合のみポーリングして読み取り、空の実行を避ける

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

- **使用方法**:

```sh
x claw feishu has-unread <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Feishu の chatid |


### x claw feishu send

テキスト/画像/ファイルメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

指定したチャットに画像メッセージを送信する

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

指定したチャットにファイルを送信する

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x claw feishu send --text](#x-claw-feishu-send-text) | 指定したチャットにテキストメッセージを送信する |
| [x claw feishu send --image](#x-claw-feishu-send-image) | 指定したチャットに画像メッセージを送信する |
| [x claw feishu send --file](#x-claw-feishu-send-file) | 指定したチャットにファイルを送信する |


### x claw feishu send --text

指定したチャットにテキストメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

- **使用方法**:

```sh
x claw feishu send --text [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | テキストメッセージの内容 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu の chatid |


### x claw feishu send --image

指定したチャットに画像メッセージを送信する


- **使用例**:

指定したチャットに画像メッセージを送信する

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

- **使用方法**:

```sh
x claw feishu send --image [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 画像ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu の chatid |


### x claw feishu send --file

指定したチャットにファイルを送信する


- **使用例**:

指定したチャットにファイルを送信する

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **使用方法**:

```sh
x claw feishu send --file [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu の chatid |


### x claw feishu update-offset

読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする


- **使用例**:

シナリオ: チャット ID の最初の 100 メッセージを既読にする；次回は 101 から開始する

```sh
x claw feishu update-offset mychatid 100
```

- **使用方法**:

```sh
x claw feishu update-offset <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Feishu の chatid |
| `#2` | オフセットを更新する先の行番号 |
