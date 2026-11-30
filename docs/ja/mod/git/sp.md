---
url: /ja/mod/git/sp.md
---
# x git sp

主に中国国内からの Bitbucket・Codeberg・GitHub・GitLab へのアクセスを最適化するためのものです。短縮名の設定とプロキシ設定を含みます

## 使用例

github、gitlab、codeberg、bitbucket に対して http・https・socks5 プロキシを localhost:9999 で設定します；これは最も一般的な用途です

```sh
x git sp setup localhost:9999

```

現在のサービスプロバイダの設定状態を表示

```sh
x git sp status

```

setup の内容をクリアします

```sh
x git sp cleanup
```

HTTP/SSH を使用して短縮名とプロキシを設定します

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | サービスプロバイダの短縮名を初期化し、プロキシを設定します |
| [x git sp cleanup](#x-git-sp-cleanup) | setup の内容をクリアします |
| [x git sp status](#x-git-sp-status) | 現在のサービスプロバイダの設定状態を表示 |


### x git sp setup

サービスプロバイダの短縮名を初期化し、プロキシを設定します


- **使用例**:

github、gitlab、codeberg、bitbucket に対して http・https・socks5 プロキシを localhost:9999 で設定します；これは最も一般的な用途です

```sh
x git sp setup localhost:9999

```

HTTP/SSH を使用して短縮名とプロキシを設定します

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **使用方法**:

```sh
x git sp setup [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--http` |  | http プロトコルでプロキシを設定します |
| `--ssh` |  | SSH プロトコルでプロキシを設定します |
| `--proxy` |  | http と SSH プロトコルでプロキシを設定します |


### x git sp cleanup

setup の内容をクリアします


- **使用方法**:

```sh
x git sp cleanup
```

### x git sp status

現在のサービスプロバイダの設定状態を表示


- **使用方法**:

```sh
x git sp status
```