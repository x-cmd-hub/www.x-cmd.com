---
url: /ja/mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

WeChat のメッセージ検索ツール

## 使用例

シナリオ: chatid mychatid の Weixin チャットにテキストメッセージを送信する

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

シナリオ: chatid mychatid の 100〜200 行目のメッセージをまとめて確認する

```sh
x claw weixin get-msg mychatid 100:200
```

シナリオ: 100 件のメッセージを処理した後、このチャット ID の読み取りオフセットを更新する

```sh
x claw weixin update-offset mychatid 100
```

シナリオ: チャット ID の未読数を取得し、Agent を起動すべきか判断する

```sh
x claw weixin unread-count mychatid
```

シナリオ: 条件付き読み取り — 未読が検出されたときだけメッセージを取得する（has-unread は終了コード 0/1 で判定）

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | テキスト/画像/ファイル/動画メッセージを送信します。注意: 内部で使われる `x weixin bot send` はまだ `--chatid` に対応していないため、メッセージはすべて単一の WeChat アカウントから送信されます。`--chatid` は claw がチャットごとの送信記録を分離するためだけに使われます。 |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | 指定したチャット ID の送信済みメッセージ履歴を取得する |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | 行番号範囲でメッセージを取得する |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | 未読メッセージ数を表示する（数値を stdout に出力） |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | 最近の未読メッセージをすべて表示する |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | 未読メッセージがあるかどうかを確認する。終了コード 0 は「あり」、1 は「なし」を意味する。stdout への出力は行わないため、スクリプトでは if や &&/&#124;&#124; で終了コードを使用してください。 |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | 読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする |


### x claw weixin send

テキスト/画像/ファイル/動画メッセージを送信します。注意: 内部で使われる `x weixin bot send` はまだ `--chatid` に対応していないため、メッセージはすべて単一の WeChat アカウントから送信されます。`--chatid` は claw がチャットごとの送信記録を分離するためだけに使われます。


- **使用例**:

テキストメッセージを送信する（--chatid は claw が内部の記録を分離するためだけに使用されます）

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

画像メッセージを送信する（--chatid は claw が内部の記録を分離するためだけに使用されます）

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

ファイルメッセージを送信する（--chatid は claw が内部の記録を分離するためだけに使用されます）

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

動画メッセージを送信する（--chatid は claw が内部の記録を分離するためだけに使用されます）

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | 指定したチャットにテキストメッセージを送信する |
| [x claw weixin send --image](#x-claw-weixin-send-image) | 指定したチャットに画像メッセージを送信する |
| [x claw weixin send --file](#x-claw-weixin-send-file) | 指定したチャットにファイルを送信する |
| [x claw weixin send --video](#x-claw-weixin-send-video) | 指定したチャットに動画メッセージを送信する |


### x claw weixin send --text

指定したチャットにテキストメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **使用方法**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | テキストメッセージの内容 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin のチャット ID |


### x claw weixin send --image

指定したチャットに画像メッセージを送信する


- **使用例**:

指定したチャットに画像メッセージを送信する

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **使用方法**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 画像ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin のチャット ID |


### x claw weixin send --file

指定したチャットにファイルを送信する


- **使用例**:

指定したチャットにファイルを送信する

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **使用方法**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin のチャット ID |


### x claw weixin send --video

指定したチャットに動画メッセージを送信する


- **使用例**:

指定したチャットに動画メッセージを送信する

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **使用方法**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 動画ファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin のチャット ID |


### x claw weixin get-sent

指定したチャット ID の送信済みメッセージ履歴を取得する


- **使用方法**:

```sh
x claw weixin get-sent <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Weixin のチャット ID |


### x claw weixin get-msg

行番号範囲でメッセージを取得する


- **使用方法**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Weixin のチャット ID |
| `#2` | 行番号範囲（例: 100:200）または開始行 |
| `#3` | 終了行番号（任意、開始行と併用します） |


### x claw weixin unread-count

未読メッセージ数を表示する（数値を stdout に出力）


- **使用方法**:

```sh
x claw weixin unread-count <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Weixin のチャット ID |


### x claw weixin recent-msg

最近の未読メッセージをすべて表示する


- **使用方法**:

```sh
x claw weixin recent-msg <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Weixin のチャット ID |


### x claw weixin has-unread

未読メッセージがあるかどうかを確認する。終了コード 0 は「あり」、1 は「なし」を意味する。stdout への出力は行わないため、スクリプトでは if や &&/&#124;&#124; で終了コードを使用してください。


- **使用例**:

シナリオ: ポーリングし、未読があるときだけ読み取って空の実行を避ける

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **使用方法**:

```sh
x claw weixin has-unread <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Weixin のチャット ID |


### x claw weixin update-offset

読み取りオフセットを指定した行番号に更新し、その行までのメッセージを既読にする


- **使用例**:

シナリオ: チャット ID の先頭 100 件のメッセージを既読にする; 次回は 101 から開始する

```sh
x claw weixin update-offset mychatid 100
```

- **使用方法**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Weixin のチャット ID |
| `#2` | オフセットを更新する行番号 |
