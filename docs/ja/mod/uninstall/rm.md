---
url: /ja/mod/uninstall/rm.md
---
# x uninstall rm

指定したパッケージマネージャーでインストールされたソフトウェアをアンインストールする

## 使用例

brew でインストールした bat をアンインストールする

```sh
x uninstall rm brew bat
```

## 使用方法

```sh
x uninstall rm <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージマネージャー<br>`brew` &#124; `apt` &#124; `dnf` &#124; `apk` &#124; `pacman` ... |
| `#2` | ソフトウェア名 |
