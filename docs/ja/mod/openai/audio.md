---
url: /ja/mod/openai/audio.md
---
# x openai audio

音声をテキストに変換し、テキストを音声に変換する

## 使用例

テキストを音声に変換

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

whisper-1 モデルで音声を認識し、英語に翻訳する

```sh
x openai audio translate --model whisper-1 test.mp3
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | テキストを音声に変換 |
| [x openai audio transcribe](#x-openai-audio-transcribe) | 音声を入力言語に文字起こしする |
| [x openai audio translate](#x-openai-audio-translate) | 音声を英語に翻訳する |


### x openai audio generate

テキストを音声に変換


- **使用方法**:

```sh
x openai audio generate
```

### x openai audio transcribe

音声を入力言語に文字起こしする


- **使用方法**:

```sh
x openai audio transcribe <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 文字起こしする音声ファイルのパス |


### x openai audio translate

音声を英語に翻訳する


- **使用方法**:

```sh
x openai audio translate <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 翻訳する音声ファイルのパス |
