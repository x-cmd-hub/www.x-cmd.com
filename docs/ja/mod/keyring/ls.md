---
url: /ja/mod/keyring/ls.md
---
# x keyring ls

エントリを列挙する(デフォルトは現在の UID のみ)。出力は service&lt;TAB&gt;namespace


::: tip
列挙の可否はバックエンドで決まります: keychain は `security dump-keychain` を解析して実際の genp 一覧が出ます。KWallet は `kwalletcli5 -l`、SecretService にはグローバル一覧がなく `secret-tool search service <svc>` のみです。Linux では `-a`(全 namespace 列出)は空になることが多く、これは仕様です。
:::


## 使用例

現在の UID のエントリを列挙する

```sh
x keyring ls
```

service で絞り込む

```sh
x keyring ls github
```

指定した namespace のエントリを表示する

```sh
x keyring ls --ns alice
```

すべての namespace を列挙する(UID 分離を回避)

```sh
x keyring ls -a
```

## 使用方法

```sh
x keyring ls [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service の任意フィルタ |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | すべての namespace を列挙する(UID 分離を回避) |
