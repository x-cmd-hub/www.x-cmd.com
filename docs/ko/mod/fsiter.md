---
url: /ko/mod/fsiter.md
---
# x fsiter

유연한 필터 옵션으로 파일/디렉터리를 반복하고 검색합니다.

깊이 우선 탐색, 파일/폴더 필터링, 숨김 파일 처리를 지원합니다.

대화형 목록과 스크립트 친화적 쿼리 기능을 모두 제공합니다.



기본 동작(서브커맨드 없음)은 현재 디렉터리의 숨기지 않은 항목을 나열합니다.


::: tip 이 옵션들은 결합할 수 있습니다: --file --hidden 은 숨김 파일을 포함한 모든 파일을 표시합니다.
--ls 의 필터 옵션:

--file: 파일만 표시

--folder: 디렉터리만 표시

--hidden: 숨김 파일 포함( . 로 시작하는 항목)

--hidden-only: 숨김 파일만 표시






스크립트에서는 --file_, --dir1_ 등 내부 함수를 사용할 수 있습니다
:::


## 예시

예시: 현재 디렉터리의 숨기지 않은 모든 항목 나열

```sh
x fsiter
```

예시: /tmp 디렉터리의 항목 나열

```sh
x fsiter /tmp
```

예시: 디렉터리 내용을 명시적으로 나열

```sh
x fsiter --ls /home
```

예시: 파일만 나열(디렉터리 제외)

```sh
x fsiter --ls --file
```

예시: 디렉터리만 나열

```sh
x fsiter --ls --folder
```

예시: 숨김 파일을 포함한 모든 항목 나열

```sh
x fsiter --ls --hidden
```

예시: 숨김 파일과 디렉터리만 나열

```sh
x fsiter --ls --hidden-only
```

예시: 숨김 파일을 포함한 모든 파일 나열

```sh
x fsiter --ls --file --hidden
```

예시: /var 에서 숨김 디렉터리를 포함한 모든 디렉터리 나열

```sh
x fsiter --ls --folder --hidden /var
```

예시: /home/user 를 깊이 우선으로 순회하며 각 항목 출력(직접 자식만)

```sh
x fsiter --dfs /home/user 0 0 echo
```

예시: 깊이 제한이 있는 DFS(maxdepth=2, 현재 + 2단계)

```sh
x fsiter --dfs /home/user 0 2 echo
```

예시: /var/log 의 항목 개수 세기

```sh
x fsiter --filecount /var/log
```

예시: 디렉터리가 비어 있는지 확인

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

예시: 현재 디렉터리에 패턴과 일치하는 파일이 있는지 확인

```sh
x fsiter --exist .bashrc && echo "Found"
```

예시: /etc 의 모든 파일(숨김 포함) 개수 세기

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

예시: 깊이 제한 1 DFS 로 파일 내용 출력(현재 디렉터리 + 하위 디렉터리)

```sh
x fsiter --dfs . 0 1 cat
```

예시: 숨김 설정 파일을 개수 제한과 함께 나열

```sh
x fsiter --ls --hidden ~/.config | head -20
```

예시: /usr/bin 의 실행 파일 개수 세기

```sh
x fsiter --filecount /usr/bin
```

예시: 패턴과 일치하는 파일을 확인하고 처리

```sh
x fsiter --exist config && cat config*
```

예시: 로그 파일을 상세 정보와 함께 나열

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

예시: 모든 소스 파일의 MD5 계산

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

예시: 깊이 제한(maxdepth=2)으로 파일 정보 가져오기

```sh
x fsiter --dfs /home 0 2 stat
```

예시: 디렉터리가 비어 있을 때만 삭제

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

예시: 숨김 디렉터리 개수 세기

```sh
x fsiter --ls --folder --hidden | wc -l
```

예시: 파일 개수를 파일로 저장

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

예시: 현재 디렉터리의 모든 .sh 파일 나열

```sh
x fsiter --glob . "*.sh"
```

예시: /etc 의 모든 .conf 파일 나열

```sh
x fsiter --glob /etc "*.conf"
```

예시: 모든 .c 및 .h 파일 나열

```sh
x fsiter --glob . "*.[ch]"
```

예시: src 디렉터리에서 test_ 로 시작하는 항목 나열

```sh
x fsiter --glob src "test_*"
```

예시: glob 매칭으로 모든 .log 파일 삭제

```sh
x fsiter --glob . "*.log" | xargs rm
```

예시: cron/default/ 디렉터리 내용 나열(끝의 / 는 디렉터리만 일치)

```sh
x fsiter --glob . "cron/default/"
```

예시: 다단계 glob - job 의 임의 하위 디렉터리에서 crontab.tsv 찾기

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

예시: 다단계 glob - 임의의 경로에서 두 단계 깊이의 crontab.tsv 찾기

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fsiter --ls](/ko/mod/fsiter/--ls.md) | 디렉터리 내용을 필터 옵션과 함께 나열(서브커맨드가 없을 때 기본값) |
| [x fsiter --dfs](/ko/mod/fsiter/--dfs.md) | 디렉터리 트리를 깊이 우선으로 순회 |
| [x fsiter --filecount](/ko/mod/fsiter/--filecount.md) | 디렉터리 내 항목 개수 세기 |
| [x fsiter --dirempty](/ko/mod/fsiter/--dirempty.md) | 디렉터리가 비어 있는지 확인(비어 있으면 0, 아니면 1 반환) |
| [x fsiter --exist](/ko/mod/fsiter/--exist.md) | 현재 디렉터리에 패턴과 일치하는 파일/디렉터리가 있는지 확인 |
| [x fsiter --count_](/ko/mod/fsiter/--count_.md) | x_ 변수로 일치하는 파일 수를 반환(현재 디렉터리에서 *pattern* 검색) |
| [x fsiter --glob](/ko/mod/fsiter/--glob.md) | 지정한 디렉터리에서 glob 패턴과 일치하는 항목 나열 |
| [x fsiter --file_](/ko/mod/fsiter/--file_.md) | [스크립트] 모든 파일 가져오기(줄바꿈 구분, x_ 통해) |
| [x fsiter --file1_](/ko/mod/fsiter/--file1_.md) | [스크립트] 첫 번째 파일만 가져오기(x_ 통해) |
| [x fsiter --file01_](/ko/mod/fsiter/--file01_.md) | [스크립트] 파일이 정확히 하나만 있을 때만 가져오기(x_ 통해) |
| [x fsiter --dir_](/ko/mod/fsiter/--dir_.md) | [스크립트] 모든 디렉터리 가져오기(줄바꿈 구분, x_ 통해) |
| [x fsiter --dir1_](/ko/mod/fsiter/--dir1_.md) | [스크립트] 첫 번째 디렉터리만 가져오기(x_ 통해) |
| [x fsiter --dir01_](/ko/mod/fsiter/--dir01_.md) | [스크립트] 디렉터리가 정확히 하나만 있을 때만 가져오기(x_ 통해) |
