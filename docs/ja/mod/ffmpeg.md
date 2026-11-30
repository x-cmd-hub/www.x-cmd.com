---
url: /ja/mod/ffmpeg.md
---
# x ffmpeg

本モジュールは環境にある ffmpeg コマンドを優先的に使用します。

現在の環境に ffmpeg コマンドがない場合、pixi モジュールを使って素早くインストールし、現在の環境に影響を与えない方法で ffmpeg を呼び出します。

## 使用例

動画を mp4 形式から avi 形式に変換する

```sh
x ffmpeg -i test.mp4 test.avi
```

動画から音声を取り出して MP3 形式で保存する

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ffmpeg --](/ja/mod/ffmpeg/--.md) | 'ffmpeg' コマンドを直接実行する |
