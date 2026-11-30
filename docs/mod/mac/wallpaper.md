---
url: /mod/mac/wallpaper.md
---
# x mac wallpaper

Desktop Wallpaper Management

## Examples

Check out the wallpaper used on Desktop 1

```sh
x mac wallpaper info 1
```

Replace the current desktop wallpaper with the image located at "$HOME/xcmd.png"

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | Get the wallpaper path of a specified desktop (Default is 1). |
| [x mac wallpaper set](#x-mac-wallpaper-set) | Set the desktop wallpaper to an image from a specified file path (must be set when not in fullscreen mode). |


### x mac wallpaper info

Get the wallpaper path of a specified desktop (Default is 1).


- **Usage**:

```sh
x mac wallpaper info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Desktop Number |


### x mac wallpaper set

Set the desktop wallpaper to an image from a specified file path (must be set when not in fullscreen mode).


- **Usage**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image Path |
| `#2` | Desktop Number (Defaulting to the current desktop) |
