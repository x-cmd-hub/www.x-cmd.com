---
url: /ja/mod/cve/recent.md
---
# x cve recent

直近に公開された CVE を表示する

## 使用例

直近で公開された 20 件の CVE を表示する（デフォルト N=20）

```sh
x cve recent
```

直近 100 件の CVE を表示する

```sh
x cve recent -n 100
```

パイプ処理のために生の TSV を出力する

```sh
x cve recent --tsv -n 50
```

## 使用方法

```sh
x cve recent
```