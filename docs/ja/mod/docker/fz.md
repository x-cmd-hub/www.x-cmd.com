---
url: /ja/mod/docker/fz.md
---
# x docker fz

fzf をPowered とする対話型の Docker 管理インターフェース。コンテナと-images にすばやくアクセスできます


::: tip
- ctrl-w: プレビューの折り返し表示の切り替え
- ctrl-r: プレビューサイズの変更または非表示
- ctrl-s/tab: ビューの切り替え（イメージ/コンテナ）
- enter: アクションメニューの開く
:::


## 使用例

対話型インターフェースを開いて、実行中のコンテナを参照・操作します

```sh
x docker fz
```

対話型インターフェースを開いて、ローカルイメージの表示や削除・実行などの操作を行います

```sh
x docker fz img
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います |
| [x docker fz ps](#x-docker-fz-ps) | 実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します |


### x docker fz img

ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います


- **使用方法**:

```sh
x docker fz img
```

### x docker fz ps

実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します


- **使用方法**:

```sh
x docker fz ps
```