---
url: /ja/mod/docker/ecpull.md
---
# x docker ecpull

Amazon ECR から Docker のベースイメージを取得する

## 使用例

ECR から alpine イメージを取得する

```sh
x docker ecpull alpine
```

ECR から特定のタグ（例: 20.04）を持つ ubuntu イメージを取得する

```sh
x docker ecpull ubuntu:20.04
```

## 使用方法

```sh
x docker ecpull
```