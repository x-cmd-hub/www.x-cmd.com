---
url: /ja/mod/uninstall.md
---
# x uninstall

異なるOSでインストール済みのソフトウェアを素早く検索し、アンインストールする。


::: tip
現在サポートされているパッケージマネージャーは次のもののみです: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg
:::


## 使用例

対話型 APP でインストール済みソフトウェアを一覧表示し、アンインストールする

```sh
x uninstall
```

brew でインストールした bat をアンインストールする

```sh
x uninstall brew bat
```

x-cmd をアンインストールする

```sh
x uninstall self
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x uninstall ls](/ja/mod/uninstall/ls.md) | システムおよびサードパーティのパッケージマネージャーでインストールされたソフトウェアを一覧表示する |
| [x uninstall rm](/ja/mod/uninstall/rm.md) | 指定したパッケージマネージャーでインストールされたソフトウェアをアンインストールする |
| [x uninstall self](/ja/mod/uninstall/self.md) | x-cmd をアンインストールする |
