---
url: /ja/mod/mac/wallpaper.md
---
# x mac wallpaper

デスクトップ壁紙の管理

## 使用例

デスクトップ 1 で使用されている壁紙を確認する

```sh
x mac wallpaper info 1
```

現在のデスクトップの壁紙を "$HOME/xcmd.png" の画像に置き換える

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | 指定したデスクトップの壁紙パスを取得する (既定値は 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | 指定したファイルパスの画像にデスクトップ壁紙を設定する (全画面表示でない状態で設定する必要があります) |


### x mac wallpaper info

指定したデスクトップの壁紙パスを取得する (既定値は 1)


- **使用方法**:

```sh
x mac wallpaper info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | デスクトップ番号 |


### x mac wallpaper set

指定したファイルパスの画像にデスクトップ壁紙を設定する (全画面表示でない状態で設定する必要があります)


- **使用方法**:

```sh
x mac wallpaper set <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 画像パス |
| `#2` | デスクトップ番号 (既定値は現在のデスクトップ) |
