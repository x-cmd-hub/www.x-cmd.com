---
url: /ja/mod/mac/re.md
---
# x mac re

Apple リマインダーを管理する CLI


::: tip
初回実行時に権限の問題が発生した場合は、[システム設定] &gt; [プライバシーとセキュリティ] &gt; [自動化] を開き、ターミナルアプリ（Terminal、iTerm、x、Alfred など）に対して「リマインダー」アプリへのアクセスを許可してください。
:::


## 使用例

2025年6月25日18:00 に「Buy milk」というリマインダーを追加する

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

「Buy milk」というリマインダーを完了としてマークする

```sh
x mac re comp "Buy milk"
```

リマインダー「Buy milk」を「Buy milk,egg」に更新し、時間を 2025年6月25日19:00 に変更する

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

すべてのリマインダーを一覧表示する

```sh
x mac re ls
```

「Buy milk」というリマインダーの詳細情報を取得する

```sh
x mac re get "Buy milk"
```

「Buy milk」というリマインダーを削除する

```sh
x mac re rm "Buy milk"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | すべてのリマインダーを一覧表示 |
| [x mac re add](#x-mac-re-add) | 新しいリマインダーを追加 |
| [x mac re comp](#x-mac-re-comp) | 指定したリマインダーを完了にする |
| [x mac re rm](#x-mac-re-rm) | 指定したリマインダーを削除 |
| [x mac re update](#x-mac-re-update) | リマインダーのタイトルまたは時刻を更新 |
| [x mac re get](#x-mac-re-get) | 指定したリマインダーの詳細情報を取得 |


### x mac re ls

すべてのリマインダーを一覧表示


- **使用方法**:

```sh
x mac re ls
```

### x mac re add

新しいリマインダーを追加


- **使用例**:

リマインダー「Buy milk」を 2025年6月25日 18:00 に追加

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **使用方法**:

```sh
x mac re add <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リマインダーのタイトル |
| `#2` | 日付（例：2025-06-24） |
| `#3` | 時刻（例：09:30） |


### x mac re comp

指定したリマインダーを完了にする


- **使用例**:

リマインダー「Buy milk」を完了にする

```sh
x mac re comp "Buy milk"
```

- **使用方法**:

```sh
x mac re comp|complete <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リマインダーのタイトル |


### x mac re rm

指定したリマインダーを削除


- **使用例**:

リマインダー「Buy milk」を削除

```sh
x mac re rm "Buy milk"
```

- **使用方法**:

```sh
x mac re rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リマインダーのタイトル |


### x mac re update

リマインダーのタイトルまたは時刻を更新


- **使用例**:

リマインダー「Buy milk」を「Buy milk,egg」に変更し、時刻を 2025年6月25日 19:00 に変更

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **使用方法**:

```sh
x mac re update <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 元のリマインダーのタイトル |
| `#2` | 新しいリマインダーのタイトル |
| `#3` | 日付と時刻（例：2025-06-24 20:30） |


### x mac re get

指定したリマインダーの詳細情報を取得


- **使用例**:

「Buy milk」という名前のリマインダーの詳細情報を取得

```sh
x mac re get "Buy milk"
```

- **使用方法**:

```sh
x mac re get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リマインダーのタイトル |
