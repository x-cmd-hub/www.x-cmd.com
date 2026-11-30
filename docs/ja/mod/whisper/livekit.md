---
url: /ja/mod/whisper/livekit.md
---
# x whisper livekit

WhisperLiveKit によるリアルタイム音声認識

## 使用例

WhisperLiveKit サーバーを起動します（デフォルトは base モデル）

```sh
x whisper livekit
```

モデルを自動取得してサーバーを起動します（デフォルト：base）

```sh
x whisper livekit run
```

medium モデルを話者分離付きで自動取得し、中国語で認識します

```sh
x whisper livekit run --model medium --diarization --language zh
```

音声ファイルを変換します（サーバー不要）

```sh
x whisper livekit transcribe meeting.wav
```

srt 形式の字幕を生成します

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## 使用方法

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 音声ファイル（任意） |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--with` |  | 追加の依存関係（mlx-whisper、voxtral-mlx、translation など） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-m`, `--model` | 使用する Whisper モデル (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | 話者分離を有効にします |
| `-l`, `--language` | 言語コード（例：en、zh、ja） |
| `--backend` | 使用するバックエンド（simulstreaming、faster-whisper） |
| `--port` | サーバーポート（デフォルト 8000） |
