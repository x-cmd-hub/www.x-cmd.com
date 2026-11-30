---
url: /ko/mod/sb.md
---
# x sb

`x sb`는 최소 권한으로 명령을 실행하는 크로스 플랫폼 샌드박스 러너입니다.

`--net`으로 네트워크 액세스를 켜고, `--tty`로 TTY 액세스를 허용하며, `--pwd`로 현재 디렉터리 액세스를 허용하는 등 Deno 스타일의 권한 제어를 지원합니다.



macOS에서는 동적으로 생성된 프로필로 `sandbox-exec`를 사용하고,

Linux에서는 pledge 방식의 제약으로 동작하며,

지원되지 않는 시스템에서는 `___X_CMD_SB_RUN_ANYWAY=1`로 실행을 강제할 수 있습니다.



전체 컨테이너 없이 경량이며 권한이 제한된 환경에서 스크립트나 도구를 보호하는 데 이상적입니다.

## 예시

curl 액세스 차단

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

`./tmp` 디렉터리 쓰기 액세스를 허용합니다. `touch /tmp/test.txt` 명령이 성공해야 합니다

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

홈 디렉터리에 접근합니다. `ls ~` 명령이 성공해야 합니다

```sh
x sb --home ls ~
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x sb airrun](/ko/mod/sb/airrun.md) | 네트워크 액세스는 금지하면서 로컬 리소스(파일 시스템, TTY 등)에 넓게 접근할 수 있도록 합니다 |
| [x sb editrun](/ko/mod/sb/editrun.md) | 지정된 디렉터리나 파일을 수정하는 작업(파일 생성, 쓰기, 삭제 등)을 허용합니다 |
| [x sb stdiorun](/ko/mod/sb/stdiorun.md) | 파일 시스템 변경과 네트워크 액세스를 금지하는 고도로 제한된 샌드박스 환경을 제공합니다 |
