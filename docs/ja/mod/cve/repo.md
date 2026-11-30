---
url: /ja/mod/cve/repo.md
---
# x cve repo

CVEProject/cvelistV5 の完全なローカルクローンを管理（旧方式）

## 使用例

CVEProject/cvelistV5 をローカルキャッシュにクローンまたはプルする

```sh
x cve repo update
```

ローカルの cvelistV5 クローンに移動する（存在しない場合は作成する）

```sh
x cve repo cd
```

ローカルクローンから 1 つの CVE ID の生の JSON を出力する

```sh
x cve repo info CVE-2024-0001
```

ローカルクローン配下のすべての CVE JSON ファイルのパスを出力する

```sh
x cve repo all
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | CVEProject/cvelistV5 がローカルキャッシュにない場合はクローンし、あればプルする |
| [x cve repo cd](#x-cve-repo-cd) | ローカルのクローンが存在することを確認してから移動する |
| [x cve repo info](#x-cve-repo-info) | ローカルクローンから 1 つの CVE ID の生の JSON を出力する |
| [x cve repo all](#x-cve-repo-all) | ローカルクローン配下のすべての CVE JSON ファイルのパスを一覧表示する |


### x cve repo update

CVEProject/cvelistV5 がローカルキャッシュにない場合はクローンし、あればプルする


- **使用方法**:

```sh
x cve repo update
```

### x cve repo cd

ローカルのクローンが存在することを確認してから移動する


- **使用方法**:

```sh
x cve repo cd
```

### x cve repo info

ローカルクローンから 1 つの CVE ID の生の JSON を出力する


- **使用方法**:

```sh
x cve repo info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | CVE ID（例: CVE-2024-0001） |


### x cve repo all

ローカルクローン配下のすべての CVE JSON ファイルのパスを一覧表示する


- **使用方法**:

```sh
x cve repo all
```