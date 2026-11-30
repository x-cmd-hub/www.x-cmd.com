---
url: /ko/start/integrity-guarantee.md
---

# 버전 코드의 무결성 보장을 위해 `hashsum`을 씁니다

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

이 값이 현재 버전의 합을 정의합니다. `$___X_CMD_ROOT_METADATA` 디렉터리의 `version_sum` 파일과 비교할 수 있습니다. 일치하지 않으면 현재 버전의 코드가 변조되었다는 뜻입니다.

`x version verify`로 현재 버전의 무결성을 직접 확인할 수도 있습니다.
