---
url: /ja/start/integrity-guarantee.md
---

# バージョンコードの完全性保証に `hashsum` を使います

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

この値は現在のバージョンのチェックサムを定義します。`$___X_CMD_ROOT_METADATA` ディレクトリにある `version_sum` ファイルと照合できます。一致しない場合、現在のバージョンのコードが改竄されたことを意味します。

`x version verify` を使えば、現在のバージョンの完全性を直接確認できます。
