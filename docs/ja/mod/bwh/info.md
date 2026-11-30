---
url: /ja/mod/bwh/info.md
---
# x bwh info

VPS の詳細情報を表示します。

## 使用例

VPS の情報を取得してターミナルに表示する

```sh
x bwh info get
```

実行中の VPS の情報を表示する

```sh
x bwh info live
```

現在使用中およびオプションでインストール済みの VPS システム情報を取得する

```sh
x bwh info availableos
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | VPS の情報を取得する |
| [x bwh info live](#x-bwh-info-live) | 実行中の VPS の情報を表示する |
| [x bwh info availableos](#x-bwh-info-availableos) | インストール済みおよび利用可能な VPS システムの情報を取得する |
| [x bwh info auditlog](#x-bwh-info-auditlog) | KiwiVM の Audit Log に表示される詳細な監査ログの配列を返します。 |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | 短時間に多すぎる API 呼び出しを行うと、KiwiVM API は数分間リクエストを破棄し始めることがあります。この呼び出し用它を監視できます。 |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | KiwiVM の Detailed Statistics に表示される詳細な使用統計の二次元配列を返します。 |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | サービス停止に関する情報を取得します。 |
| [x bwh info brief](#x-bwh-info-brief) | データ使用量と次回のリセット時刻についての簡潔なレポート |


### x bwh info get

VPS の情報を取得する


- **使用方法**:

```sh
x bwh info get
```

### x bwh info live

実行中の VPS の情報を表示する


- **使用方法**:

```sh
x bwh info live
```

### x bwh info availableos

インストール済みおよび利用可能な VPS システムの情報を取得する


- **使用方法**:

```sh
x bwh info availableos
```

### x bwh info auditlog

KiwiVM の Audit Log に表示される詳細な監査ログの配列を返します。


- **使用方法**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

短時間に多すぎる API 呼び出しを行うと、KiwiVM API は数分間リクエストを破棄し始めることがあります。この呼び出し用它を監視できます。


- **使用方法**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

KiwiVM の Detailed Statistics に表示される詳細な使用統計の二次元配列を返します。


- **使用方法**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

サービス停止に関する情報を取得します。


- **使用方法**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

データ使用量と次回のリセット時刻についての簡潔なレポート


- **使用方法**:

```sh
x bwh info brief
```