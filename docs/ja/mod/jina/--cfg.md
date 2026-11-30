---
url: /ja/mod/jina/--cfg.md
---
# x jina --cfg

apikey などの設定項目を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | 設定項目を出力する |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | API キー |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | 埋め込みモデルの選択 |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | ランカー（re-ranker）モデルの選択 |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | プロキシの設定 |
| [x jina --cfg set](#x-jina-cfg-set) | jina の設定を行う |
| [x jina --cfg rm](#x-jina-cfg-rm) | 指定した設定項目を削除する |


### x jina --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

API キー


- **使用方法**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

埋め込みモデルの選択


- **使用方法**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

ランカー（re-ranker）モデルの選択


- **使用方法**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

プロキシの設定


- **使用方法**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

jina の設定を行う


- **使用方法**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | プライベートトークン |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | 埋め込みモデルの選択 |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | ランカー（re-ranker）モデルの選択 |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | プロキシ設定 |


### x jina --cfg set apikey=

プライベートトークン


- **使用方法**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

埋め込みモデルの選択


- **使用方法**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

ランカー（re-ranker）モデルの選択


- **使用方法**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

プロキシ設定


- **使用方法**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

指定した設定項目を削除する


- **使用方法**:

```sh
x jina --cfg|cfg rm
```