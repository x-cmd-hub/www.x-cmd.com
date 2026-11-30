---
url: /ja/mod/mac/tidsudo.md
---
# x mac tidsudo

sudo 認証の TouchID サポートを管理する

## 使用例

sudo 認証に指紋 (TouchID) を使用し、失敗した場合はパスワード認証にフォールバックする

```sh
x mac tidsudo enable
```

現在の TouchID 認証状態を確認する

```sh
x mac tidsudo status
```

sudo 認証の TouchID を無効にし、パスワード認証のみに戻す

```sh
x mac tidsudo disable
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | sudo 認証に TouchID が有効かどうかを確認する |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | sudo 認証に指紋 (TouchID) を使用し、失敗した場合はパスワード認証にフォールバックする |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | sudo 認証の TouchID を無効にし、パスワード認証のみに戻す |


### x mac tidsudo status

sudo 認証に TouchID が有効かどうかを確認する


- **使用方法**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

sudo 認証に指紋 (TouchID) を使用し、失敗した場合はパスワード認証にフォールバックする


- **使用方法**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

sudo 認証の TouchID を無効にし、パスワード認証のみに戻す


- **使用方法**:

```sh
x mac tidsudo disable
```