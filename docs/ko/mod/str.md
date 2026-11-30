---
url: /ko/mod/str.md
---
# x str

고성능 문자열 처리 모듈로 다양한 문자열 연산을 제공합니다.

대소문자 변환, 트림, 분할, 치환, 인코딩/디코딩,

해시 계산 등을 지원합니다.

저수준 모듈이므로 하위 명령 수준 help는 지원하지 않습니다.


::: tip 이는 저수준 고성능 모듈이며, 모든 TLDR 예시는 루트 수준에 있습니다.
파이프 입력과 인자 입력 두 가지를 모두 지원합니다.
:::

::: info `split` 계열은 `eval`을 사용해 결과를 호출 측 셸 배열에 다시 쓰기 때문에
bash/zsh에서만 동작하며, 배열 구문이 없는 셸(예: dash/sh)에서는

동작하지 않습니다.

필수 형식:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

마지막 인수는 대상 배열 이름입니다. 셸 간 동작을 일관되게 하려면

here-string 형식을 권장합니다.
:::


## 예시

예: 문자열을 대문자로 변환

```sh
x str upper hello
```

예: 파이프를 통해 문자열을 소문자로 변환

```sh
echo "Hello World" | x str lower
```

예: 문자열 양 끝의 공백 제거

```sh
x str trim "  hello  "
```

예: 앞쪽 공백 제거

```sh
x str triml "  hello"
```

예: 뒤쪽 공백 제거

```sh
x str trimr "hello  "
```

예: 인덱스 1~3 구간 추출(결과: bc)

```sh
x str slice abcdef 1:3
```

예: 마지막 문자를 제외하고 추출(결과: abcde)

```sh
x str slice abcdef 0:-1
```

예: 마지막 2문자를 제외하고 추출(결과: abcd)

```sh
x str slice abcdef 0:-2
```

예: 인덱스 2부터 끝까지 추출(결과: cdef)

```sh
x str slice abcdef 2:
```

예: 처음부터 인덱스 3까지 추출(결과: abc)

```sh
x str slice abcdef :3
```

예: 마지막 3문자 추출(결과: def)

```sh
x str slice abcdef -3:
```

예: -5부터 -2까지 추출(결과: bcd)

```sh
x str slice abcdef -5:-2
```

예: 인덱스 2부터 3글자 추출, C 스타일(결과: cde)

```sh
x str substr abcdef 2 3
```

예: here-string로 분할하고 결과를 배열 arr에 기록

```sh
x str split "," arr <<<a,b,c
```

예: 분할한 뒤 배열의 각 요소 출력

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

예: 콜론으로 분할하고 각 세그먼트를 한 줄씩 출력

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

예: 첫 번째 일치 항목 교체

```sh
x str replace "hello world" world bash
```

예: 모든 일치 항목 교체

```sh
x str replace_all "a,b,a" a x
```

예: 여러 문자열을 쉼표로 연결

```sh
x str join "," a b c
```

예: 문자열 길이 계산

```sh
x str len hello
```

예: 'he'로 시작하는지 확인

```sh
x str startswith "hello" "he"
```

예: 'lo'로 끝나는지 확인

```sh
x str endswith "hello" "lo"
```

예: Base64 인코딩

```sh
x str base64 hello
```

예: Base64 디코딩

```sh
x str unbase64 aGVsbG8=
```

예: MD5 해시 계산

```sh
x str md5 hello
```

예: SHA256 해시 계산

```sh
x str sha256 hello
```

예: DOS 줄바꿈을 Unix로 변환

```sh
x str dos2unix file.txt
```

예: Unix 줄바꿈을 DOS로 변환

```sh
x str unix2dos file.txt
```

예: 문자를 10번 반복

```sh
x str repeat "*" 10
```

예: 부분 문자열의 인덱스 찾기

```sh
x str indexof "hello world" world
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x str upper](/ko/mod/str/upper.md) | 문자열을 대문자로 변환 |
| [x str lower](/ko/mod/str/lower.md) | 문자열을 소문자로 변환 |
| [x str trim](/ko/mod/str/trim.md) | 문자열 양 끝의 공백 문자 제거 |
| [x str triml](/ko/mod/str/triml.md) | 문자열 앞쪽의 공백 문자 제거 |
| [x str trimr](/ko/mod/str/trimr.md) | 문자열 뒤쪽의 공백 문자 제거 |
| [x str split](/ko/mod/str/split.md) | 구분자로 문자열 분할 |
| [x str replace](/ko/mod/str/replace.md) | 처음 일치하는 부분 문자열 교체 |
| [x str replace_all](/ko/mod/str/replace_all.md) | 모든 일치하는 부분 문자열 교체 |
| [x str md5](/ko/mod/str/md5.md) | MD5 해시 값 계산 |
| [x str sha256](/ko/mod/str/sha256.md) | SHA256 해시 값 계산 |
| [x str base64](/ko/mod/str/base64.md) | Base64 인코딩 |
| [x str unbase64](/ko/mod/str/unbase64.md) | Base64 디코딩 |
| [x str join](/ko/mod/str/join.md) | 구분자로 여러 문자열 연결 |
| [x str len](/ko/mod/str/len.md) | 문자열 길이 계산 |
| [x str slice](/ko/mod/str/slice.md) | 부분 문자열 추출(인덱스는 0부터 시작). 두 가지 스타일:
- slice: Python 스타일, 시작:끝을 콜론으로 구분(예: 1:3, 0:-1), 음수 인덱스는 끝에서부터 계산
- substr: C 스타일, 시작 위치와 길이를 지정(예: substr str 2 3) |
| [x str startswith](/ko/mod/str/startswith.md) | 문자열이 지정된 접두사로 시작하는지 확인 |
| [x str endswith](/ko/mod/str/endswith.md) | 문자열이 지정된 접미사로 끝나는지 확인 |
| [x str indexof](/ko/mod/str/indexof.md) | 문자열에서 부분 문자열의 위치 인덱스 찾기 |
| [x str repeat](/ko/mod/str/repeat.md) | 문자열을 지정한 횟수만큼 반복 |
| [x str work](/ko/mod/str/work.md) | 문자열 일괄 처리 프레임워크 |
| [x str ml](/ko/mod/str/ml.md) | 여러 줄 텍스트 처리(줄바꿈, 트림 등) |
| [x str regex](/ko/mod/str/regex.md) | 정규식 매칭 |
| [x str dos2unix](/ko/mod/str/dos2unix.md) | DOS/Windows 줄바꿈을 Unix로 변환 |
| [x str unix2dos](/ko/mod/str/unix2dos.md) | Unix 줄바꿈을 DOS/Windows로 변환 |
