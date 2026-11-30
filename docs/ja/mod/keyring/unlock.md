---
url: /ja/mod/keyring/unlock.md
---
# x keyring unlock

任意。macOS では実際に解除し、他の OS は no-op + 通知(デーモン管理)


::: tip
macOS のみ: 他の OS のキーチェーンは daemon / ログインセッションが解除するため、CLI の unlock はありません。Linux の secret_service / kwallet はユーザーログイン時に自動で解除され、Windows の Credential Manager もログオン時に解除されます。再度強制的に解除させるには、ログアウトしてからログインし直してください。
:::


## 使用例

macOS はパスワード入力を促す。他の OS は no-op + 通知

```sh
x keyring unlock
```

macOS スクリプト: パスワードを一度流してロック解除

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## 使用方法

```sh
x keyring unlock
```