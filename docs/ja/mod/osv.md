---
url: /ja/mod/osv.md
---
# x osv

`osv` モジュールは OSV (Open Source Vulnerabilities) プロジェクトの CLI です。主にオープンソースの脆弱性情報を取得し、脆弱性スキャナツールを統合して、開発者やユーザーがソフトウェアのセキュリティ問題をより適切に解決できるよう支援します。

OSV は Google が開始したオープンソースプロジェクトで、統一され、アクセスしやすいオープンソースの脆弱性データベースを提供することを目的としています。公式サイトは https://osv.dev です。

## 使用例

指定した脆弱性 ID の情報を取得する ( osv-*、cve-* 形式、大文字と小文字は区別しません )

```sh
x osv osv-2020-111
```

osv-scanner でシステムにインストール済みのパッケージやローカルプロジェクトの依存関係をスキャンし、統一された SARIF レポートを生成します

```sh
x osv sarif
```

指定したディレクトリの pip プロジェクトの依存関係をスキャンし、統一された SARIF レポートを JSON 形式で生成します

```sh
x osv sarif pip --json "<project dir>"
```

指定したソフトウェアのバージョンの脆弱性情報を照会する

```sh
x osv q -p jq -v 1.7.1
```

指定したソフトウェアの脆弱性情報を照会する

```sh
x osv q -p OSS-Fuzz,jq
```

OSV-2020-111 の脆弱性情報を取得し、JSON 形式で出力する。

```sh
x osv vuln --json OSV-2020-111
```

osv.dev サイトで git に関連する脆弱性情報を検索します。

```sh
x osv : git
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x osv ls](/ja/mod/osv/ls.md) | すべての Cloud Storage を一覧表示 |
| [x osv q](/ja/mod/osv/q.md) | 指定したパッケージとバージョンの脆弱性情報を照会する |
| [x osv eco](/ja/mod/osv/eco.md) | OSV がサポートするエコシステムを一覧表示 |
| [x osv scanner](/ja/mod/osv/scanner.md) | osv-scanner で脆弱性をスキャン |
| [x osv sarif](/ja/mod/osv/sarif.md) | osv-scanner でシステムにインストール済みのパッケージやローカルプロジェクトの依存関係をスキャンし、統一された SARIF レポートを生成します |
| [x osv vuln](/ja/mod/osv/vuln.md) | 指定した脆弱性 ID の情報を取得する |
| [x osv ddgo](/ja/mod/osv/ddgo.md) | osv.dev サイトで指定した内容を検索 |
| [x osv ddgoai](/ja/mod/osv/ddgoai.md) | osv.dev サイトで特定のコンテンツを検索し、AI で要約する |
