---
url: /ja/mod/weixin/listen.md
---
# x weixin listen

WeChat メッセージをロングポーリングで取得

## 使用例

メッセージの監視を開始

```sh
x weixin listen poll
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | 新着メッセージをロングポーリングで取得 |


### x weixin listen poll

新着メッセージをロングポーリングで取得


- **使用方法**:

```sh
x weixin listen poll [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | ポーリングのタイムアウト（ミリ秒） |
