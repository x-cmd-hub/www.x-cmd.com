---
url: /ja/mod/mac/dock.md
---
# x mac dock

Dock を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac dock size](#x-mac-dock-size) | Dock のアイコンサイズを確認する |
| [x mac dock resize](#x-mac-dock-resize) | Dock のアイコンサイズを調整する |
| [x mac dock autohide](#x-mac-dock-autohide) | Dock を隠すか表示する |
| [x mac dock magnification](#x-mac-dock-magnification) | Dock のマウスホバー時の拡大効果 |
| [x mac dock orientation](#x-mac-dock-orientation) | Dock の位置を変更する |


### x mac dock size

Dock のアイコンサイズを確認する


- **使用方法**:

```sh
x mac dock size
```

### x mac dock resize

Dock のアイコンサイズを調整する


- **使用方法**:

```sh
x mac dock resize <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 値を調整する (範囲は 16 から 128) |


### x mac dock autohide

Dock を隠すか表示する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac dock autohide enable](#x-mac-dock-autohide-enable) | Dock を隠す |
| [x mac dock autohide disable](#x-mac-dock-autohide-disable) | Dock を表示する |


### x mac dock autohide enable

Dock を隠す


- **使用方法**:

```sh
x mac dock autohide enable
```

### x mac dock autohide disable

Dock を表示する


- **使用方法**:

```sh
x mac dock autohide disable
```

### x mac dock magnification

Dock のマウスホバー時の拡大効果


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac dock magnification enable](#x-mac-dock-magnification-enable) | 拡大効果を有効にする |
| [x mac dock magnification disable](#x-mac-dock-magnification-disable) | 拡大効果を無効にする |


### x mac dock magnification enable

拡大効果を有効にする


- **使用方法**:

```sh
x mac dock magnification enable
```

### x mac dock magnification disable

拡大効果を無効にする


- **使用方法**:

```sh
x mac dock magnification disable
```

### x mac dock orientation

Dock の位置を変更する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac dock orientation bottom](#x-mac-dock-orientation-bottom) | Dock を画面の下端に移動する |
| [x mac dock orientation left](#x-mac-dock-orientation-left) | Dock を画面の左側に移動する |
| [x mac dock orientation right](#x-mac-dock-orientation-right) | Dock を画面の右側に移動する |


### x mac dock orientation bottom

Dock を画面の下端に移動する


- **使用方法**:

```sh
x mac dock orientation bottom
```

### x mac dock orientation left

Dock を画面の左側に移動する


- **使用方法**:

```sh
x mac dock orientation left
```

### x mac dock orientation right

Dock を画面の右側に移動する


- **使用方法**:

```sh
x mac dock orientation right
```