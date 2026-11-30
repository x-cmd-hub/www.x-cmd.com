---
url: /ko/mod/uptime/idle.md
---
# x uptime idle

부팅 이후 누적 유휴 시간을 초 단위로 표시 (모든 코어 합계)


::: tip
Linux는 /proc/uptime을 직접 읽고, macOS는 Python ctypes로 Mach API host_processor_info를 호출합니다
:::


## 사용법

```sh
x uptime idle
```