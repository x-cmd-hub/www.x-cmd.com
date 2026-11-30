---
url: /ko/mod/assert.md
---
# x assert

테스트 결과를 검증하기 위한 단언 도구.



실패하면 0이 아닌 종료 코드를 반환합니다.

프로젝트: https://github.com/x-bash/assert


::: tip 테스트 모범 사례:
1. 명령 성공에는 'x assert -- [ test ]' 사용
2. 예상 실패에는 'x assert ! cmd' 사용
3. 변수를 따옴표로 감싸기: 'x assert === "$a" "$b"'
4. ^ 로 부정: 'x assert is-file ^nonexist'
5. 변수 누수 탐지: 'x assert var save' → 함수 호출 → 'x assert var cmp'
:::


## 예시

테스트: 명령이 0을 반환하여 성공하는지 검증

```sh
x assert true [ 1 -eq 1 ]
```

테스트: 명령이 0이 아닌 값으로 실패하는지 검증

```sh
x assert ! false
```

테스트: stderr을 무시하고 명령이 성공하는지 검증

```sh
x assert exit-0 noisy_cmd
```

테스트: 여러 값이 모두 정수인지 일괄 검증

```sh
x assert is-int 1 2 3 4 5
```

테스트: 여러 부동소수점 수를 일괄 검증

```sh
x assert is-float 3.14 2.718 0.5
```

테스트: 여러 양의 정수(&gt;0)를 일괄 검증

```sh
x assert is-positive 42 100 999
```

테스트: 여러 변수가 설정되어 있는지 일괄 검증

```sh
x assert is-set HOME PATH USER
```

테스트: 여러 변수가 설정되지 않았음을 일괄 검증(^ 부정)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

테스트: 여러 값이 모두 같은지 검증(3개 이상)

```sh
x assert === "$a" "$b" "$c" "$d"
```

테스트: 값이 여러 후보 중 하나에 해당하는지 검증

```sh
x assert == "$status" pending running completed failed
```

테스트: 복잡한 정규식 매칭

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

테스트: glob이 여러 패턴(4개 이상) 중 하나와 일치

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

테스트: 여러 파일이 존재하는지 일괄 검증

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

테스트: 여러 디렉터리가 존재하는지 일괄 검증

```sh
x assert is-folder /tmp /var /home
```

테스트: 여러 파일이 존재하지 않음을 일괄 검증(^ 부정)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

테스트: stdout 출력 검증(heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

테스트: stdout 출력 검증(파이프)

```sh
echo expected | x assert stdout cat
```

테스트: stderr 출력 검증

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

테스트: 사용자 정의 종료 코드 검증

```sh
x assert return-42 mycmd
```

테스트: 변수 스냅샷 저장

```sh
x assert var save
```

테스트: 스냅샷 비교(변수 누수 탐지)

```sh
x assert var cmp
```

테스트: 함수가 실수로 전역 변수를 수정하는지 탐지

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

테스트: 새 변수 my_func_result 허용(+선언)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

테스트: count와 status 변경 허용(:선언)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

테스트: 명령이 특정 종료 코드로 실패하는지 검증

```sh
x assert exit-42 false
```

테스트: 여러 단언을 결합하여 복잡한 검증 수행

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## 사용법

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--`, `true` | 명령이 0을 반환하며 성공할 것으로 예상 (예: x assert -- [ -f file ]) |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x assert set-errexit](/ko/mod/assert/set-errexit.md) | errexit 모드 활성화: 단언 실패 시 즉시 스크립트 종료 |
| [x assert unset-errexit](/ko/mod/assert/unset-errexit.md) | errexit 모드 비활성화 |
| [x assert var](/ko/mod/assert/var.md) | 변수 스냅샷: save는 저장, cmp는 변경 비교 (+신규/-삭제/:변경), print는 출력 |
| [x assert is-nonempty](/ko/mod/assert/is-nonempty.md) | 파일이 비어 있지 않을 것으로 예상 (크기 &gt; 0) |
| [x assert is-int](/ko/mod/assert/is-int.md) | 정수를 기대합니다. 여러 값 지원 |
| [x assert is-float](/ko/mod/assert/is-float.md) | 부동소수점 수를 기대합니다 |
| [x assert is-positive](/ko/mod/assert/is-positive.md) | 양의 정수(&gt;0)를 기대합니다. 참고: 0은 양수가 아닙니다 |
| [x assert is-eq](/ko/mod/assert/is-eq.md) | 두 값이 같을 것으로 예상 |
| [x assert is-set](/ko/mod/assert/is-set.md) | 변수가 설정되어 있을 것으로 예상. ^var로 미설정 확인 |
| [x assert is-exsited](/ko/mod/assert/is-exsited.md) | ไฟล์/ไดเรกทอรีมีอยู่โดยคาดหวัง |
| [x assert is-file](/ko/mod/assert/is-file.md) | 일반 파일을 기대합니다 |
| [x assert is-folder](/ko/mod/assert/is-folder.md) | 디렉터리를 기대합니다 |
| [x assert is-pipe](/ko/mod/assert/is-pipe.md) | 이름 있는 파이프(FIFO)를 기대합니다 |
| [x assert is-socket](/ko/mod/assert/is-socket.md) | 소켓 파일을 기대합니다 |
| [x assert is-link](/ko/mod/assert/is-link.md) | 심볼릭 링크를 기대합니다 |
| [x assert is-readable](/ko/mod/assert/is-readable.md) | 파일을 읽을 수 있을 것으로 예상 |
| [x assert is-writable](/ko/mod/assert/is-writable.md) | 파일을 쓸 수 있을 것으로 예상 |
| [x assert is-executable](/ko/mod/assert/is-executable.md) | 파일을 실행할 수 있을 것으로 예상 |
| [x assert ===](/ko/mod/assert/===.md) | 모든 값이 같을 것으로 예상 |
| [x assert ==](/ko/mod/assert/==.md) | 첫 번째 값이 목록 중 하나와 일치할 것으로 예상 |
| [x assert =-](/ko/mod/assert/=-.md) | 값이 케이스 패턴(glob)과 일치할 것으로 예상 |
| [x assert ==-](/ko/mod/assert/==-.md) | คาดหวังว่าค่าอยู่ในค่าที่ให้มา (ไม่สนตัวพิมพ์ใหญ่เล็ก) |
| [x assert stdout](/ko/mod/assert/stdout.md) | stdout이 stdin 내용과 같을 것으로 예상(heredoc 방식) |
| [x assert stderr](/ko/mod/assert/stderr.md) | stderr이 stdin 내용과 같을 것으로 예상 |
| [x assert ypart](/ko/mod/assert/ypart.md) | คาดหวังว่าเนื้อหา yml มีหรือเท่ากับเนื้อหาที่คาดหวัง |
