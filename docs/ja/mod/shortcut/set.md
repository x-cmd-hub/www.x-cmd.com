---
url: /ja/mod/shortcut/set.md
---
# x shortcut set

ショートカット名と、その終点となるコマンド文字列を設定する

## 使用例

`xd` を `x docker` のショートカットに設定する

```sh
x shortcut set --x-cmd docker xd
```

`m` を `x mac` のショートカットに設定する

```sh
x shortcut set --x-cmd mac m
```

`ll` を `ls -lah` のショートカットに設定する

```sh
x shortcut set --cmd 'ls -lah' ll
```

`dps` を `x docker ps` のショートカットに設定する

```sh
x shortcut set --x-cmd 'docker ps' dps
```

`gs` を `git status` のショートカットに設定する

```sh
x shortcut set --cmd 'git status' gs
```

`gl` を `git log --oneline -20` のショートカットに設定する

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

`xd` の advise 補完ファイルを設定する

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

openai カテゴリの下に chat のショートカットを設定する

```sh
x shortcut set --category openai --x-cmd openai chat
```

## 使用方法

```sh
x shortcut set [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--platform` |  | ショートカットを特定のプラットフォームでのみ有効にする |
| `--cmd` |  | ショートカットが実行するコマンドを指定する。`--x-cmd` と同時には使用できない |
| `--x-cmd` |  | ショートカットが実行する x-cmd モジュールのコマンドを指定する。`--cmd` と同時には使用できない |
| `--category` |  | ショートカット名のカテゴリを指定する |
| `--advise` |  | ショートカット名の advise 補完ファイルを指定する |
| `--status` |  | ショートカット名の状態を指定する |
