---
url: /ja/mod/docker/refit.md
---
# x docker refit

指定した Docker イメージを再ビルドする

## 使用例

Alpine イメージを基に、ビルド時に `apk add jq` を実行する 'alpine-with-jq' という名前のローカルイメージを作成する。

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Alpine イメージを基に、ビルド時に `prepare.sh` スクリプトを実行する 'alpine-with-jq' という名前のローカルイメージを作成する。

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Ubuntu イメージを基に、ビルド時に `apt install -y nodejs` を実行する 'ubuntu-with-nodejs' という名前のローカルイメージを作成する。

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## 使用方法

```sh
x docker refit
```