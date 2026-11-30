---
url: /ja/mod/osv/vuln.md
---
# x osv vuln

指定した脆弱性 ID の情報を取得する

## 使用例

OSV-2020-111 の脆弱性情報を取得する。

```sh
x osv vuln OSV-2020-111
```

OSV-2020-111 の脆弱性情報を取得し、JSON 形式で出力する。

```sh
x osv vuln --json OSV-2020-111
```

## 使用方法

```sh
x osv vuln [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 脆弱性 ID |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yml` | YAML 形式で出力 |
| `--json` | JSON 形式で出力 |
