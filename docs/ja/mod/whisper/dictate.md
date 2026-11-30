---
url: /ja/mod/whisper/dictate.md
---
# x whisper dictate

音声からテキストへ

## 使用方法

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | 認識する音声ファイルのパス |
| `-m`, `--model` &lt;name&gt; |  | 認識に使用するモデルを明示的に指定します |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | 結果をファイルに出力します |
| `-t`, `--threads` &lt;N&gt; |  | 計算に使用するスレッド数 |
| `-p`, `--processors` &lt;N&gt; |  | 計算に使用するプロセッサ数 |
| `-ot`, `--offset-t` &lt;N&gt; |  | 時間オフセット（ミリ秒） |
| `-on`, `--offset-n` &lt;N&gt; |  | セグメントインデックスのオフセット |
| `-d`, `--duration` &lt;N&gt; |  | 処理する音声の長さ（ミリ秒） |
| `-mc`, `--max-context` &lt;N&gt; |  | 保存するテキストコンテキストトークンの最大数 |
| `-ml`, `--max-len` &lt;N&gt; |  | セグメントの最大長（文字数） |
| `-bo`, `--best-of` &lt;N&gt; |  | 保持する最良候補の数 |
| `-bs`, `--beam-size` &lt;N&gt; |  | ビーム探索のビームサイズ |
| `-wt`, `--word-thold` &lt;N&gt; |  | 単語タイムスタンプの確率しきい値 |
| `-et`, `--entropy-thold` &lt;N&gt; |  | デコーダー失敗のエントロピーしきい値 |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | デコーダー失敗の対数確率しきい値 |
| `-l`, `--language` &lt;LANG&gt; |  | 発話言語 |
| `--prompt` &lt;PROMPT&gt; |  | 初期プロンプト |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | エンコード推論に使用する OpenVINO デバイス |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | 結果を CSV ファイルに出力します |
| `--json` | 結果を JSON ファイルに出力します |
| `--txt` | 結果をテキストファイルに出力します |
| `--srt` | 結果を srt（字幕）ファイルに出力します |
| `--karaok` | カラオケビデオ生成用のスクリプトを出力します |
| `-fp`, `--font-path` | カラオケ動画用の等幅フォントのパス |
| `-ovtt`, `--output-vtt` | 結果を vtt ファイルに出力します |
| `-sow`, `--split-on-word` | トークンではなく単語で分割します |
| `-debug`, `--debug-mode` | デバッグモードを有効にします |
| `-tr`, `--translate` | 音声言語から英語へ翻訳します |
| `-di`, `--diarize` | ステレオ音声の話者分離 |
| `-tdrz`, `--tinydiarize` | tinydiarize を有効にします（tdrz モデルが必要） |
| `-nf`, `--no-fallback` | デコード中に温度フォールバックを使用しません |
| `-ojf`, `--output-json-full` | JSON ファイルにより多くの情報を含めます |
| `-ps`, `--print-special` | 特殊トークンを出力します |
| `-pc`, `--print-colors` | 色を付けます |
| `-pp`, `--print-progress` | 進捗を表示します |
| `-nt`, `--no-timestamps` | タイムスタンプを出力しません |
| `-dl`, `--detect-language` | 言語を自動検出してから終了します |
| `-ls`, `--log-score` | トークンの最良デコーダースコアを記録します |
| `-ng`, `--no-gpu` | GPU を無効にします |
