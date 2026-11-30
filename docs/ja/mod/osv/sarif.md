---
url: /ja/mod/osv/sarif.md
---
# x osv sarif

osv-scanner でシステムにインストール済みのパッケージやローカルプロジェクトの依存関係をスキャンし、統一された SARIF レポートを生成します

## 使用例

apt でインストールされたパッケージをスキャンし、統一された SARIF レポートを生成します

```sh
x osv sarif dpkg
```

指定したディレクトリの npm プロジェクトの依存関係をスキャンし、統一された SARIF レポートを生成します

```sh
x osv sarif npm project/dir/
```

指定したディレクトリの pip プロジェクトの依存関係をスキャンし、統一された SARIF レポートを JSON 形式で生成します

```sh
x osv sarif pip project/dir/ --json
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | システムとプロジェクトの脆弱性を自動スキャンする（現在は pip と npm のプロジェクトのみ自動スキャンに対応） |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | dpkg パッケージをスキャン |
| [x osv sarif apk](#x-osv-sarif-apk) | apk パッケージをスキャン |
| [x osv sarif docker](#x-osv-sarif-docker) | Docker イメージをスキャン |
| [x osv sarif pip](#x-osv-sarif-pip) | pip プロジェクトをスキャン |
| [x osv sarif npm](#x-osv-sarif-npm) | npm プロジェクトをスキャン |


### x osv sarif auto

システムとプロジェクトの脆弱性を自動スキャンする（現在は pip と npm のプロジェクトのみ自動スキャンに対応）


- **使用方法**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

dpkg パッケージをスキャン


- **使用方法**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

apk パッケージをスキャン


- **使用方法**:

```sh
x osv sarif apk
```

### x osv sarif docker

Docker イメージをスキャン


- **使用方法**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Docker イメージ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--all` | すべての Docker イメージをスキャン |


### x osv sarif pip

pip プロジェクトをスキャン


- **使用方法**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yml` | YAML 形式で出力 |
| `--json` | JSON 形式で出力 |
| `--csv` | CSV 形式で出力 |


### x osv sarif npm

npm プロジェクトをスキャン


- **使用方法**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロジェクトパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yml` | YAML 形式で出力 |
| `--json` | JSON 形式で出力 |
| `--csv` | CSV 形式で出力 |
