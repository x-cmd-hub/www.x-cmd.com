---
url: /ja/mod/webtop/image.md
---
# x webtop image

webtop イメージの管理

## 使用例

ローカルのすべての webtop イメージの一覧を表示する

```sh
x webtop img ls
```

webtop 用の Ubuntu KDE イメージを取得する

```sh
x webtop img pull ubuntu-kde
```

webtop の ubuntu-kde イメージを削除する

```sh
x webtop img rm ubuntu-kde
```

このスクリプトは ubuntu-kde イメージを加工するために使用されます。加工後のイメージにはサフィックス "custom" が付けられます。

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | webtop イメージの一覧 |
| [x webtop image pull](#x-webtop-image-pull) | webtop イメージを取得 |
| [x webtop image rm](#x-webtop-image-rm) | webtop 镜像を削除 |
| [x webtop image refit](#x-webtop-image-refit) | webtop イメージの調整が必要です（特定のフォントのインストールなど） |


### x webtop image ls

webtop イメージの一覧


- **使用方法**:

```sh
x webtop image|img ls
```

### x webtop image pull

webtop イメージを取得


- **使用例**:

webtop 用の Ubuntu KDE イメージを取得

```sh
x webtop image pull ubuntu-kde
```

- **使用方法**:

```sh
x webtop image|img pull <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop イメージ |


### x webtop image rm

webtop 镜像を削除


- **使用例**:

webtop 用の ubuntu-kde イメージію削除

```sh
x webtop image rm ubuntu-kde
```

- **使用方法**:

```sh
x webtop image|img rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop イメージ |


### x webtop image refit

webtop イメージの調整が必要です（特定のフォントのインストールなど）


- **使用例**:

agent.sh スクリプトで ubuntu-kde イメージを調整し、作成したイメージには識別用のサフィックス "agent" を付けました

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **使用方法**:

```sh
x webtop image|img refit <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop イメージ |
| `#2` | カスタム識別子 |
