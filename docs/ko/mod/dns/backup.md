---
url: /ko/mod/dns/backup.md
---
# x dns backup

현재 DNS 상태를 이름이 지정된 백업으로 저장한다


::: tip 백업 파일은 `$___X_CMD_ROOT_DATA/dns/backup/<name>.json` 에 저장됩니다.
`x dns restore` 와 함께 사용하면 DNS를 변경하기 전에 현재 상태를 저장할 수 있습니다.
:::


## 사용법

```sh
x dns backup
```