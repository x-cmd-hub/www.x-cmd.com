---
url: /ja/mod/qywx/listen.md
---
# x qywx listen

WebSocket のロングコネクションで WXwork のメッセージを待ち受ける

## 使用例

待ち受けを開始する (stdout に出力)

```sh
x qywx listen
```

メッセージを JSON 形式で出力する

```sh
x qywx listen --json
```

待ち受けを開始してメッセージをファイルに保存する

```sh
x qywx listen --fp
```

## 使用方法

```sh
x qywx listen [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--fp` | 受信したメッセージをデータファイルに保存する |
| `--json` | JSON 形式で出力する |
