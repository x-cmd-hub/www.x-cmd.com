---
url: /ja/mod/termux/prepare.md
---
# x termux prepare

Termux での x-cmd の動作を良好にするために必要なパッケージをインストールします

## 使用例

Termux での x-cmd の動作を良好にするために推奨されるすべてのパッケージをインストールします。x termux prep all と同じです

```sh
x termux prep
```

Termux での x-cmd の動作を良好にするために最低限の推奨パッケージをインストールします

```sh
x termux prep min
```

## 使用方法

```sh
x termux prepare|prep <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | インストールするパッケージのセット (既定値は all、候補: min, all) |
