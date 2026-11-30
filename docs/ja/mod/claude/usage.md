---
url: /ja/mod/claude/usage.md
---
# x claude usage

トークン使用量とコストを分析する

## 使用例

過去 7 日間のトークン使用量とコストを表示する

```sh
x claude usage
```

2025-12-25 から現在までのトークン使用量とコストを表示します

```sh
x claude usage daily --start 2025-12-25
```

プロジェクトごとにグループ化したトークン使用量とコストを表示する

```sh
x claude usage projects
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | 日別のトークン使用量とコスト |
| [x claude usage monthly](#x-claude-usage-monthly) | 月間のトークン使用量とコスト |
| [x claude usage projects](#x-claude-usage-projects) | プロジェクトごとのトークン使用量とコスト |


### x claude usage daily

日別のトークン使用量とコスト


- **使用方法**:

```sh
x claude usage daily [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--start` |  | 開始日 |
| `--end` |  | 終了日 |


### x claude usage monthly

月間のトークン使用量とコスト


- **使用方法**:

```sh
x claude usage monthly [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--start` |  | 開始月 |
| `--end` |  | 終了月 |


### x claude usage projects

プロジェクトごとのトークン使用量とコスト


- **使用方法**:

```sh
x claude usage projects
```