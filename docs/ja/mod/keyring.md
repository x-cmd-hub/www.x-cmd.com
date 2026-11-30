---
url: /ja/mod/keyring.md
---
# x keyring

システムレベルで暗号化されたローカルメモ: 鍵 / 認証情報 / 重要な情報(API トークン / SSH 秘密鍵 / DB パスワード / TLS 証明書 / サービスアカウント / 平文で置きたくない機密データ)を OS ネイティブの暗号化された資格情報ストア(macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager)に保存します。システムレベルのセキュリティで保護され、ローカルディスク上で暗号化して保管されます。.env ファイルもシェル履歴も使わずに、シェルやセッションをまたいで利用できます。namespace のデフォルトは x-cmd-&lt;UID&gt; です。アクセスごとの認証 / ネットワーク承認 / デバイス間同期には op/bw/vault を使ってください。


::: tip
用途の範囲: ローカル + OS レベルの暗号化 + 保存時の暗号化 = 小さな暗号メモ。次に向きます: 平文で置きたくないものすべて — API トークン / SSH 秘密鍵 / DB パスワード / リカバリコード / TLS クライアント証明書 / サービスアカウント。向かないもの: アクセスごとの認証 / ネットワーク承認(`op/bw/vault`)/ デバイス間同期(iCloud Keychain の `cget/cset/cls`、または別のツール)。
:::

::: tip
UID namespace: `--ns` のデフォルトは x-cmd-&lt;UID&gt;。同じ UID のスクリプト同士は上書きされ、後書きが勝ちます。独立した領域を持たせたい場合は `--ns` を個別に指定します (例: `--ns deploy-bot`、`--ns ci-runner`)。
:::

::: tip
`set` の入力: `printf '%s' "$pw" | x keyring set ...` を推奨 (`echo` は末尾改行が付くため避ける)。または tty の無音プロンプトも可。空パスワードは拒否されます。
:::

::: tip
同じ UID のスクリプトはあなたの全エントリをダンプできます: macOS は `security find-generic-password -w`、Linux は `security secret-tool search` + DBus、Windows は `CredEnumerate`。x keyring はこの層を阻止しません — 3 つの OS でモデルは同じです。重要なエントリは OS キーチェーンに置かず、本当に機敏なものは op/bw/vault を使ってください。
:::

::: tip
`lock` / `unlock` が実際に効くのは macOS のみで、他の OS は daemon / ログインセッションが管理するため CLI はありません。**本命は保存時の暗号化であり、lock/unlock はオプションです。**
:::


## 使用例

保存: トークン / 秘密鍵 / 重要な情報を keychain のエントリ (github, alice) に書き込む

```sh
x keyring set github alice
```

取得: スクリプト内で $(x keyring get github alice) によりシークレットをそのまま読み取れる

```sh
x keyring get github alice
```

スクリプトから: 平文をシェル履歴に残さないよう、stdin でパスワードをパイプする

```sh
printf '%s' "$pw" | x keyring set github alice
```

監査: 自分が保存したエントリ一覧を確認する

```sh
x keyring ls
```

任意: macOS では実際に keychain をロック。Linux / Windows は 데몬管理のため no-op + 通知

```sh
x keyring lock
```

iCloud Keychain (macOS): `set` と同じですが、Apple デバイスと同期します

```sh
x keyring cset github alice
```

バックエンド切替: Linux では SecretService / KWallet、macOS では Keychain

```sh
x keyring backend set secret_service
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x keyring get](/ja/mod/keyring/get.md) | keychain から保存済みのパスワードを取得する |
| [x keyring get_](/ja/mod/keyring/get_.md) | スクリプト向けの get — 変数に書き込む。スクリプト内でバイト単位で往復させる場合に |
| [x keyring set](/ja/mod/keyring/set.md) | keychain にパスワードを書き込む。namespace のデフォルトは x-cmd-&lt;UID&gt;。パスワードは stdin で渡す(または tty の無音プロンプト) |
| [x keyring ls](/ja/mod/keyring/ls.md) | エントリを列挙する(デフォルトは現在の UID のみ)。出力は service&lt;TAB&gt;namespace |
| [x keyring rm](/ja/mod/keyring/rm.md) | エントリを削除する |
| [x keyring lock](/ja/mod/keyring/lock.md) | 任意。macOS では実際にロックし、他の OS は no-op + 通知 |
| [x keyring unlock](/ja/mod/keyring/unlock.md) | 任意。macOS では実際に解除し、他の OS は no-op + 通知(デーモン管理) |
| [x keyring cget](/ja/mod/keyring/cget.md) | iCloud Keychain から取得(検証: macOS のみ。`c` = cloud)。ログイン用 keychain をバイパスし、Apple デバイス間で同期します |
| [x keyring cget_](/ja/mod/keyring/cget_.md) | スクリプト向けの cget — iCloud Keychain から変数に読み込む。スクリプト内でバイト単位で往復させる場合に |
| [x keyring cset](/ja/mod/keyring/cset.md) | iCloud Keychain に保存(検証: macOS のみ)。Apple デバイスと同期します |
| [x keyring cls](/ja/mod/keyring/cls.md) | iCloud Keychain の一覧(検証: macOS のみ) |
| [x keyring crm](/ja/mod/keyring/crm.md) | iCloud Keychain から削除(検証: macOS のみ) |
| [x keyring backend](/ja/mod/keyring/backend.md) | OS バックエンドを切り替え・照会する(keychain / secret_service / kwallet / windows / null) |
