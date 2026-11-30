---
url: /ja/mod/mac/note.md
---
# x mac note

Apple Notes のコマンドラインインターフェース


::: tip
初回実行時に権限の問題が発生した場合は、[システム設定] &gt; [プライバシーとセキュリティ] &gt; [自動化] を開き、ターミナルアプリ（Terminal、iTerm、x、Alfred など）に対して「メモ」アプリへのアクセスを許可してください。
:::


## 使用例

note1 という名前のメモを追加する

```sh
x mac note add note1
```

note1 という名前のメモを開く

```sh
x mac note open note1
```

note1 という名前のメモを削除する

```sh
x mac note rm note1
```

すべての Apple Notes のメモを一覧表示する

```sh
x mac note ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Apple Notes のすべてのメモを一覧表示 |
| [x mac note get](#x-mac-note-get) | 指定したメモの詳細情報を取得 |
| [x mac note open](#x-mac-note-open) | 名前でメモを開く |
| [x mac note open_new](#x-mac-note-open-new) | 新しい空のメモを開く |
| [x mac note add](#x-mac-note-add) | 新しいメモを追加 |
| [x mac note add_folder](#x-mac-note-add-folder) | 新しいフォルダを追加 |
| [x mac note rm](#x-mac-note-rm) | 名前でメモを削除 |
| [x mac note rm_folder](#x-mac-note-rm-folder) | 名前でフォルダを削除 |


### x mac note ls

Apple Notes のすべてのメモを一覧表示


- **使用方法**:

```sh
x mac note ls
```

### x mac note get

指定したメモの詳細情報を取得


- **使用例**:

タイトルが "note1" のメモの詳細情報を取得

```sh
x mac re get "note1"
```

- **使用方法**:

```sh
x mac note get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | メモのタイトル |


### x mac note open

名前でメモを開く


- **使用例**:

note1 という名前のメモを開く

```sh
x mac note open note1
```

- **使用方法**:

```sh
x mac note open|open_note <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | メモ名 |


### x mac note open_new

新しい空のメモを開く


- **使用方法**:

```sh
x mac note open_new
```

### x mac note add

新しいメモを追加


- **使用例**:

note1 という名前のメモを追加

```sh
x mac note add note1
```

x-cmd フォルダに note1 という名前のメモを追加

```sh
x mac note add x-cmd note1
```

x-cmd フォルダ内の mac サブフォルダに note1 という名前のメモを追加

```sh
x mac note add x-cmd mac note1
```

- **使用方法**:

```sh
x mac note add <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 親フォルダ名 |
| `#2` | 子フォルダ名 |
| `#3` | メモ名 |


### x mac note add_folder

新しいフォルダを追加


- **使用例**:

x-cmd という名前のフォルダを追加

```sh
x mac note add_folder x-cmd
```

x-cmd フォルダに mac という名前のサブフォルダを追加

```sh
x mac note add_folder x-cmd mac
```

- **使用方法**:

```sh
x mac note add_folder <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | フォルダ名 |
| `#2` | 子フォルダ名 |


### x mac note rm

名前でメモを削除


- **使用例**:

note1 という名前のメモを削除

```sh
x mac note rm note1
```

x-cmd フォルダから "note1" という名前のメモを削除

```sh
x mac note rm x-cmd note1
```

x-cmd フォルダの mac サブフォルダにある note1 というメモを削除

```sh
x mac note rm x-cmd mac note1
```

- **使用方法**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 親フォルダ名 |
| `#2` | 子フォルダ名 |
| `#3` | メモ名 |


### x mac note rm_folder

名前でフォルダを削除


- **使用例**:

x-cmd フォルダを削除

```sh
x mac note rm_folder x-cmd
```

x-cmd フォルダ内の mac サブディレクトリを削除

```sh
x mac note rm_folder x-cmd mac
```

- **使用方法**:

```sh
x mac note rm_folder <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | フォルダ名 |
| `#2` | 子フォルダ名 |
