---
url: /ja/mod/mac/vpn.md
---
# x mac vpn

VPN 接続の管理

## 使用例

利用可能なすべての VPN 接続を一覧表示

```sh
x mac vpn ls
```

MyVPN という名前の VPN 接続を起動

```sh
x mac vpn start MyVPN
```

MyVPN という名前の VPN 接続を停止

```sh
x mac vpn stop MyVPN
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | 利用可能な VPN 接続を一覧表示 |
| [x mac vpn status](#x-mac-vpn-status) | 指定した VPN 接続の状態を確認 |
| [x mac vpn show](#x-mac-vpn-show) | 指定した VPN 接続の設定を表示 |
| [x mac vpn start](#x-mac-vpn-start) | 指定した VPN 接続を起動 |
| [x mac vpn stop](#x-mac-vpn-stop) | 指定した VPN 接続を停止 |


### x mac vpn ls

利用可能な VPN 接続を一覧表示


- **使用方法**:

```sh
x mac vpn ls
```

### x mac vpn status

指定した VPN 接続の状態を確認


- **使用方法**:

```sh
x mac vpn status <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | VPN 名前 |


### x mac vpn show

指定した VPN 接続の設定を表示


- **使用方法**:

```sh
x mac vpn show <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | VPN 名前 |


### x mac vpn start

指定した VPN 接続を起動


- **使用方法**:

```sh
x mac vpn start <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | VPN 名前 |


### x mac vpn stop

指定した VPN 接続を停止


- **使用方法**:

```sh
x mac vpn stop <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | VPN 名前 |
