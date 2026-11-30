---
url: /ja/mod/theme/use.md
---
# x theme use

コマンドラインプロンプトのテーマをグローバルに使用する

## 使用例

'robby' テーマをプロンプトテーマとして使用して設定する

```sh
x theme use robby
```

現在の vscode セッションで 'robby' コマンドラインテーマを使用するように設定する

```sh
x theme use --vscode robby
```

セッション開始時にランダムなテーマを使用・設定する

```sh
x theme use random
```

範囲 "ys,ya,vitesse" からランダムなテーマを使用・設定する

```sh
x theme use random "ys,ya,vitesse"
```

## 使用方法

```sh
x theme use <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | テーマ名 |
