---
url: /ja/mod/apt/mirror.md
---
# x apt mirror

Debian/Ubuntu 用の apt ミラーを設定する

## 使用例

apt のミラーソースを清華大学ミラー (TUNA) に設定する

```sh
x apt mirror set tuna
```

利用可能なミラーソースを一覧表示する

```sh
x apt mirror ls
```

ミラー設定を復元する

```sh
x apt mirror unset
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | 列出当前可用的镜像源 |
| [x apt mirror current](#x-apt-mirror-current) | 获取当前镜像源的 url |
| [x apt mirror set](#x-apt-mirror-set) | 设置镜像源，从当前的镜像源中选择一个然后进行设置 |
| [x apt mirror unset](#x-apt-mirror-unset) | 复原镜像配置 |


### x apt mirror ls

列出当前可用的镜像源


- **使用方法**:

```sh
x apt mirror ls
```

### x apt mirror current

获取当前镜像源的 url


- **使用方法**:

```sh
x apt mirror current
```

### x apt mirror set

设置镜像源，从当前的镜像源中选择一个然后进行设置


- **使用方法**:

```sh
x apt mirror set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 镜像源的名称 |


### x apt mirror unset

复原镜像配置


- **使用方法**:

```sh
x apt mirror unset
```