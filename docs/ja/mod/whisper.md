---
url: /ja/mod/whisper.md
---
# x whisper

ローカルAI音声認識。whisper.cpp の詳細については https://github.com/ggerganov/whisper.cpp をご覧ください


::: tip
- 初回の使用では whisper.cpp が自動的にダウンロードされます。
:::


## 使用例

対話形式でモデルを選択し、音声ファイルをテキストとして認識します

```sh
x whisper <audio file>
```

音声認識に medium モデルを使用します

```sh
x whisper -m medium -f <audio file>
```

結果を字幕ファイル test.srt に保存します

```sh
x whisper dictate --srt -o test <audio file>
```

srt サブタイトルを動画に埋め込みます

```sh
x whisper merge <srt file> <video file>
```

WhisperLiveKit サーバーを起動します（デフォルトは base モデル）

```sh
x whisper livekit
```

medium モデルを話者分離付きで自動取得し、中国語で認識します

```sh
x whisper livekit run --model medium --diarization --language zh
```

音声ファイルを変換します（サーバー不要）

```sh
x whisper livekit transcribe meeting.wav
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x whisper dictate](/ja/mod/whisper/dictate.md) | 音声からテキストへ |
| [x whisper model](/ja/mod/whisper/model.md) | ローカルモデルの管理 |
| [x whisper merge](/ja/mod/whisper/merge.md) | 字幕を動画に埋め込みます |
| [x whisper livekit](/ja/mod/whisper/livekit.md) | WhisperLiveKit によるリアルタイム音声認識 |
