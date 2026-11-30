---
url: /ja/mod/mac/name.md
---
# x mac name

デバイス名の管理

## 使用例

現在の macOS デバイス名情報を取得する

```sh
x mac name get
```

デバイス名を "MyMac" に設定する

```sh
x mac name set MyMac
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | 現在のホスト名情報を取得する (コンピューター名、ホスト名、ローカルホスト名など) |
| [x mac name set](#x-mac-name-set) | macOS デバイスの名前を設定する。コンピューター名、ホスト名、ローカルホスト名、NetBIOS 名に適用される |


### x mac name get

現在のホスト名情報を取得する (コンピューター名、ホスト名、ローカルホスト名など)


- **使用方法**:

```sh
x mac name get
```

### x mac name set

macOS デバイスの名前を設定する。コンピューター名、ホスト名、ローカルホスト名、NetBIOS 名に適用される


- **使用方法**:

```sh
x mac name set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 設定する新しい名前 |
