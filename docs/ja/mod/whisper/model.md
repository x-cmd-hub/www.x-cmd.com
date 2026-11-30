---
url: /ja/mod/whisper/model.md
---
# x whisper model

ローカルモデルの管理

## 使用例

モデルの保存場所を問い合わせます

```sh
x whisper model which <model name>
```

base モデルを model/test ディレクトリにエクスポートします

```sh
x whisper model export base model/test
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | ダウンロード可能なすべてのモデルを一覧表示します |
| [x whisper model which](#x-whisper-model-which) | モデルの保存場所を問い合わせます |
| [x whisper model download](#x-whisper-model-download) | 指定したモデルをダウンロードします |
| [x whisper model export](#x-whisper-model-export) | 指定したモデルをエクスポートします |
| [x whisper model import](#x-whisper-model-import) | 指定したモデルをインポートします |
| [x whisper model rm](#x-whisper-model-rm) | 指定したモデルを削除します |


### x whisper model ls

ダウンロード可能なすべてのモデルを一覧表示します


- **使用方法**:

```sh
x whisper model ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | JSON 形式で出力します |
| `--csv` | CSV 形式で出力します |


### x whisper model which

モデルの保存場所を問い合わせます


- **使用方法**:

```sh
x whisper model which <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x whisper model download

指定したモデルをダウンロードします


- **使用方法**:

```sh
x whisper model download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x whisper model export

指定したモデルをエクスポートします


- **使用方法**:

```sh
x whisper model export <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |
| `#2` | ファイルパス |


### x whisper model import

指定したモデルをインポートします


- **使用方法**:

```sh
x whisper model import <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルパス |
| `#2` | モデル名 |


### x whisper model rm

指定したモデルを削除します


- **使用方法**:

```sh
x whisper model rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |
