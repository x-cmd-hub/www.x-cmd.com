---
url: /ja/mod/uptime/idle.md
---
# x uptime idle

起動からの累積アイドル秒数を表示する（全コアの合計）


::: tip
Linux は /proc/uptime を直接読む。macOS は Python の ctypes で Mach API host_processor_info を呼び出す
:::


## 使用方法

```sh
x uptime idle
```