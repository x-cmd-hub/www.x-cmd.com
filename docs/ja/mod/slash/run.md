---
url: /ja/mod/slash/run.md
---
# x slash run

x agent request 経由で指定した slash command を実行する

## 使用例

例: 説明文付きで review を実行する

```sh
x slash run review "Check the changes in this PR"
```

例: 説明文を添えて直接実行する

```sh
/review "Check the changes in this PR"
```

例: review のメタ情報を表示する

```sh
/review --info
```

例: review の完全な内容を表示する

```sh
/review --cat
```

## 使用方法

```sh
x slash run [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | slash command の名前 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--info` | 実行せずに slash command のメタ情報を表示する |
| `--cat` | 実行せずに slash command の完全な内容を表示する |
| `--debug` | デバッグモードを有効化し、JSON の解析とイベントログをリアルタイムに出力する |
| `--quick` | 可能な限り高速に、思考プロセスを短縮する |
