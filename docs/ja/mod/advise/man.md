---
url: /ja/mod/advise/man.md
---
# x advise man

x-cmd/advise と bash/zsh-completion の advise jso ファイルを管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | 現在の x-cmd/advise と completion がサポートする補完コマンドの一覧を表示する |
| [x advise man update](#x-advise-man-update) | x-cmd/advise と completion パッケージの更新を確認する |
| [x advise man rm](#x-advise-man-rm) | x-cmd/advise または bash/zsh-completion で指定した補完ファイルを削除する |
| [x advise man which](#x-advise-man-which) | x-cmd/advise または bash/zsh-completion で指定した補完ファイルのパスを返す |
| [x advise man load](#x-advise-man-load) | x-cmd/advise または bash/zsh-completion を使ってコマンド補完を読み込む |


### x advise man ls

現在の x-cmd/advise と completion がサポートする補完コマンドの一覧を表示する



::: warning
BASH_VERSION が 4.2 未満の場合、bash-completion は使用できません
:::


- **使用方法**:

```sh
x advise man ls
```

### x advise man update

x-cmd/advise と completion パッケージの更新を確認する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | 強制更新で x-cmd/advise パッケージをダウンロードする |
| [x advise man update completion](#x-advise-man-update-completion) | 強制更新で bash/zsh-completion パッケージをダウンロードする |
| [x advise man update all](#x-advise-man-update-all) | 強制更新で x-cmd/advise と bash/zsh-completion パッケージをダウンロードする |


### x advise man update x-cmd

強制更新で x-cmd/advise パッケージをダウンロードする


- **使用方法**:

```sh
x advise man update x-cmd
```

### x advise man update completion

強制更新で bash/zsh-completion パッケージをダウンロードする


- **使用方法**:

```sh
x advise man update completion
```

### x advise man update all

強制更新で x-cmd/advise と bash/zsh-completion パッケージをダウンロードする


- **使用方法**:

```sh
x advise man update all
```

### x advise man rm

x-cmd/advise または bash/zsh-completion で指定した補完ファイルを削除する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | x-cmd/advise で指定した補完ファイルを削除する |
| [x advise man rm completion](#x-advise-man-rm-completion) | bash/zsh-completion で指定した補完ファイルを削除する |


### x advise man rm x-cmd

x-cmd/advise で指定した補完ファイルを削除する


- **使用方法**:

```sh
x advise man rm x-cmd <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | x-cmd/advise の補完ファイル |


### x advise man rm completion

bash/zsh-completion で指定した補完ファイルを削除する


- **使用方法**:

```sh
x advise man rm completion <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | bash/zsh-completion の補完ファイル |


### x advise man which

x-cmd/advise または bash/zsh-completion で指定した補完ファイルのパスを返す



::: warning
BASH_VERSION が 4.2 未満の場合、bash-completion は使用できません
:::


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | x-cmd/advise で指定した補完ファイルのパスを返す |
| [x advise man which completion](#x-advise-man-which-completion) | bash/zsh-completion で指定した補完ファイルのパスを返す |


### x advise man which x-cmd

x-cmd/advise で指定した補完ファイルのパスを返す



::: tip
`x advise man ls x-cmd` で advise のどのコマンドに補全があるか確認できます
:::


- **使用方法**:

```sh
x advise man which x-cmd <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | x-cmd/advise の補完ファイル |


### x advise man which completion

bash/zsh-completion で指定した補完ファイルのパスを返す



::: tip
`x advise man ls completion` で bash/zsh-completion のどのコマンドに補完があるか確認できます
:::


- **使用方法**:

```sh
x advise man which completion <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | bash/zsh-completion の補完ファイル |


### x advise man load

x-cmd/advise または bash/zsh-completion を使ってコマンド補完を読み込む



::: warning
BASH_VERSION が 4.2 未満の場合、bash-completion は使用できません
:::


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | x-cmd/advise を使ってコマンド補完を読み込む |
| [x advise man load completion](#x-advise-man-load-completion) | bash/zsh-completion を使ってコマンド補完を読み込む |
| [x advise man load all](#x-advise-man-load-all) | x-cmd/advise と bash/zsh-completion を使ってコマンド補完を読み込む |


### x advise man load x-cmd

x-cmd/advise を使ってコマンド補完を読み込む


- **使用方法**:

```sh
x advise man load x-cmd <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | x-cmd/advise の補完ファイル |


### x advise man load completion

bash/zsh-completion を使ってコマンド補完を読み込む


- **使用方法**:

```sh
x advise man load completion
```

### x advise man load all

x-cmd/advise と bash/zsh-completion を使ってコマンド補完を読み込む


- **使用方法**:

```sh
x advise man load all
```