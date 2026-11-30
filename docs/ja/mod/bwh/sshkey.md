---
url: /ja/mod/bwh/sshkey.md
---
# x bwh sshkey

VPS の SSH キーを管理します。

## 使用例

現在の VPS に関連付けられた SSH キーを取得して表示します。

```sh
x bwh sshkey get
```

現在の VPS の SSH キーを更新します。  新しい SSH キーを引数として渡してください。

```sh
x bwh sshkey update <new_sshkey>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Hypervisor Vault 内の VM ごとの SSH キーを更新する。 |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Hypervisor Vault に保存されている SSH キー、および Billing Portal に保存されているキーを取得する。 |


### x bwh sshkey update

Hypervisor Vault 内の VM ごとの SSH キーを更新する。


- **使用方法**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Hypervisor Vault に保存されている SSH キー、および Billing Portal に保存されているキーを取得する。


- **使用方法**:

```sh
x bwh sshkey get
```