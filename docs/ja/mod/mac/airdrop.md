---
url: /ja/mod/mac/airdrop.md
---
# x mac airdrop

AirDrop の管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac airdrop status](#x-mac-airdrop-status) | 現在の AirDrop の公開状態を確認 |
| [x mac airdrop set](#x-mac-airdrop-set) | AirDrop の公開モードを設定 |


### x mac airdrop status

現在の AirDrop の公開状態を確認


- **使用方法**:

```sh
x mac airdrop status
```

### x mac airdrop set

AirDrop の公開モードを設定


- **使用例**:

現在の AirDrop の公開状態を確認

```sh
x mac airdrop status
```

AirDrop を連絡帐のみに公開するよう設定

```sh
x mac airdrop set contacts
```

- **使用方法**:

```sh
x mac airdrop set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開モード<br>`everyone` &#124; `contacts` &#124; `off` |
