---
url: /ja/mod/osv/cookbook-1.md
---

# x osv - オープンソース脆弱性のスキャンとクエリツール

`x osv` モジュールは、OSV (Open Source Vulnerabilities) プロジェクトとやり取りするためのコマンドラインツールです。OSV プロジェクトは、統一してアクセスしやすいオープンソースソフトウェア脆弱性データベースを提供することを目的としており、公式サイトは [https://osv.dev](https://osv.dev) です。`x osv` は開発者や利用者がオープンソースの脆弱性情報を取得しやすくし、脆弱性スキャンツールを統合することで、ソフトウェアのセキュリティ問題へよりよく対処できるようにします。

::: tip
OSV は PyPI、npm、Go など複数のエコシステムに対応したオープンソース脆弱性データベースです
:::

## 脆弱性情報を調べる

`x osv q` コマンドは、指定したパッケージとバージョンの脆弱性を調べるために使います。パッケージ名 (`-p` または `--pkg`)、バージョン番号 (`-v` または `--version`)、コミットハッシュ (`-c` または `--commit`) のいずれかを指定して問い合わせできます。

```bash
# jq バージョン 1.7.1 の脆弱性を調べる
x osv q -p jq -v 1.7.1

# OSS-Fuzz と jq の脆弱性を調べる
x osv q -p OSS-Fuzz,jq

# 特定のコミットの脆弱性を調べる
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## 脆弱性の詳細を取得する

`x osv vuln` コマンドは、特定の脆弱性 ID の詳細情報を取得するために使います。脆弱性 ID を直接入力でき（例: `OSV-2020-111`、大文字小文字は区別しません）、必要に応じて `--json` や `--yml` パラメータで出力形式を指定できます。

```bash
# OSV-2020-111 の脆弱性情報を取得する
x osv vuln OSV-2020-111

# OSV-2020-111 の脆弱性情報を取得して JSON 形式で出力する
x osv vuln --json OSV-2020-111
```

## 対応しているエコシステムを一覧する

`x osv eco` コマンドは、OSV が対応しているすべてのエコシステムを一覧します。

```bash
x osv eco
```

## osv-scanner で脆弱性をスキャンする

`x osv scanner` コマンドは `osv-scanner` ツールを使い、プロジェクトディレクトリやファイルなど各種メディアに含まれる依存関係をスキャンして、結果を OSV データベースと照合します。

```bash
# プロジェクトディレクトリの依存関係をスキャンする
x osv scanner project/dir/

# 特定のファイル（requirements.txt、package-lock.json など）をスキャンする
x osv scanner --lockfile requirements.txt
```

::: info
`osv scanner fix` コマンド（試験的機能）は、マニフェストやロックファイルをスキャンして脆弱性を探し、修正案を提案します
:::

## SARIF レポートを生成する

`x osv sarif` コマンドは `osv-scanner` を使い、システムにインストールされたパッケージやローカルのプロジェクト依存関係をスキャンして、統一された SARIF (Static Analysis Results Interchange Format) レポートを生成します。スキャンを対象とするパッケージマネージャー（`dpkg`、`apk`、`pip`、`npm`、`docker` など）を選べますし、出力形式（`--json`、`--yml`、`--csv` など）も指定できます。

```bash
# dpkg パッケージをスキャンして SARIF レポートを生成する
x osv sarif dpkg

# 指定したディレクトリの npm プロジェクトの依存関係をスキャンして JSON 形式の SARIF レポートを生成する
x osv sarif npm project/dir/ --json

# 指定したディレクトリの pip プロジェクトの依存関係をスキャンして SARIF レポートを生成する
x osv sarif pip project/dir/
```

::: tip
`x osv sarif auto` コマンド（試験的機能）は、システムの脆弱性とプロジェクトの脆弱性を自動的にスキャンします（現在サポートされているのは pip プロジェクトと npm プロジェクトの自動スキャンのみです）
:::

## osv.dev サイトで検索する

`x osv :` コマンド（`:` をプレフィックスに使う）は、osv.dev サイトで指定された内容を検索します。`x osv ::` コマンド（`::` をプレフィックスに使う）は osv.dev サイトで指定された内容を検索し、AI で要約します。

```bash
# osv.dev サイトで "git" に関する脆弱性を検索する
x osv : git

# osv.dev サイトで "git" を検索して AI で要約する
x osv :: git
```

## まとめ

`x osv` は、オープンソースソフトウェアの脆弱性を調べる・スキャンする・分析するためのツール一式を提供します。コマンドとパラメータを組み合わせれば、プロジェクト内のセキュリティ問題を効率よく管理し解決できます。詳しくは [https://x-cmd.com](https://x-cmd.com) をご覧ください。
