---
url: /ja/mod/keyring/backend.md
---
# x keyring backend

OS バックエンドを切り替え・照会する(keychain / secret_service / kwallet / windows / null)


::: tip
優先順位: 環境変数 &gt; マーカーファイル &gt; OS 自動判定(Darwin = keychain、Linux = secret_service、Windows = ローカル Credential Manager)。
:::

::: tip
`windows` バックエンド: Windows Credential Manager に保存します(`x keyring backend set windows`)。初回呼び出しは約 1 秒のコールドスタート степениかかかり、頻度の低い利用には十分です。
:::

::: tip
`null` = keychain を無効化。CI / サンドボックスに便利です。
:::


## 使用例

利用可能なバックエンドを列挙する

```sh
x keyring backend ls
```

有効なバックエンドを表示する

```sh
x keyring backend get
```

secret_service に固定する

```sh
x keyring backend set secret_service
```

Windows Credential Manager に固定する

```sh
x keyring backend set windows
```

keychain を完全に無効化する(すべての操作を拒否)

```sh
x keyring backend set null
```

## 使用方法

```sh
x keyring backend
```