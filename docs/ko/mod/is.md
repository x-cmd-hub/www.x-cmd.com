---
url: /ko/mod/is.md
---
# x is

값이 기대 조건을 충족하는지 확인하는 값 검사 도구입니다.

여러 값의 일괄 검사를 지원하며 모두 통과한 경우에만 성공을 반환합니다.


::: tip 모범 사례:
1. 여러 값 일괄 검사: 'x is int 1 2 3 4 5'
2. 설정되지 않은 변수 검사: 'x is unset VAR1 VAR2'
3. 어떤 파일이 가장 최신인지 검사: 'x is newest target src/* lib/*'
:::


## 예시

정수 확인: 여러 값이 정수인지 일괄 검증

```sh
x is int 42 100 -5 0
```

부동소수점 확인: 여러 값이 부동소수점인지 일괄 검증

```sh
x is float 3.14 -2.5 .5
```

양수 확인: 여러 값이 0 이상인지 일괄 검증

```sh
x is positive 1 10 100
```

음수 확인: 여러 값이 0 미만인지 일괄 검증

```sh
x is negative -1 -10 -100
```

범위 확인: 값이 [1,100] 범위 안인지 검증

```sh
x is minmax 1 100 50 75
```

동등성: 모든 값이 같은지 확인

```sh
x is eq "a" "a" "a"
```

멤버십: 값이 후보 목록에 있는지 확인

```sh
x is within "ok" pending success failed
```

구분자 목록: 쉼표로 구분된 목록에 값이 있는지 확인

```sh
x is in "b" "a,b,c,d"
```

IP 확인: 값이 IPv4 주소인지 검증

```sh
x is ip 192.168.1.1 10.0.0.1
```

파일 최신도: 파일이 와일드카드 일치보다 새로운지 확인

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

파일 최신도: 파일이 와일드카드 일치보다 오래된지 확인

```sh
x is oldest cache.txt /tmp/*.tmp
```

변수 확인: 변수가 설정되지 않았는지 검증

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

대화형: 대화형 세션에서 실행 중인지 확인

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: Windows Subsystem for Linux에서 실행 중인지 확인

```sh
x is wsl && echo "In WSL"
```

Termux: Android의 Termux 터미널에서 실행 중인지 확인

```sh
x is termux && echo "In Termux"
```

적합성: 환경이 advise 기능을 지원하는지 확인

```sh
x is suitable_advise_env && x advise enable
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x is int](/ko/mod/is/int.md) | 값이 정수인지 확인. 여러 값 일괄 검사 지원, 모두 통과해야 함 |
| [x is float](/ko/mod/is/float.md) | 값이 부동소수점인지 확인 (소수점 필요). 일괄 검사 지원 |
| [x is positive](/ko/mod/is/positive.md) | 값이 0 이상의 정수인지 확인. 일괄 검사 지원 |
| [x is negative](/ko/mod/is/negative.md) | 값이 0 미만의 정수인지 확인. 일괄 검사 지원 |
| [x is minmax](/ko/mod/is/minmax.md) | 값이 [min,max] 범위 안인지 확인. 형식: x is minmax MIN MAX VALUE... |
| [x is eq](/ko/mod/is/eq.md) | 여러 값이 같은지 확인. 인수가 없으면 stdin에서 읽음 |
| [x is within](/ko/mod/is/within.md) | 첫 번째 값이 다음 후보 목록에 있는지 확인 |
| [x is in](/ko/mod/is/in.md) | 구분자 목록에 값이 있는지 확인, 기본값은 쉼표. 구분자는 접미사로 지정: in-, in_, in:, in/, in&#124; 는 -, _, :, /, &#124; 사용. 예: x is in a a,b,c |
| [x is ip](/ko/mod/is/ip.md) | 값이 IPv4 주소인지 확인. 일괄 검사 지원 |
| [x is newest](/ko/mod/is/newest.md) | 첫 번째 파일이 다른 파일보다 새로운지 확인. 와일드카드 지원 |
| [x is oldest](/ko/mod/is/oldest.md) | 첫 번째 파일이 다른 파일보다 오래된지 확인. 와일드카드 지원 |
| [x is unset](/ko/mod/is/unset.md) | 변수가 설정되지 않았는지 확인. 여러 변수 일괄 검사 지원 |
| [x is interactive](/ko/mod/is/interactive.md) | 현재 세션이 대화형인지 확인 (PS1 또는 $-에 i가 포함되어 있는지 검사) |
| [x is interactive_tty](/ko/mod/is/interactive_tty.md) | stdin이 대화형 TTY인지 확인 ([ -t 0 ]) |
| [x is interactiveshell](/ko/mod/is/interactiveshell.md) | 현재 셸이 대화형인지 확인 ($-에 i가 포함되어 있는지 검사) |
| [x is repl](/ko/mod/is/repl.md) | 현재 REPL 모드인지 확인 ($___X_CMD_REPL 검사) |
| [x is stdout2tty](/ko/mod/is/stdout2tty.md) | stdout이 TTY에 연결되어 있는지 확인 ([ -t 1 ]) |
| [x is wsl](/ko/mod/is/wsl.md) | WSL에서 실행 중인지 확인 (uname -r 및 /proc/version 검사) |
| [x is cygwin](/ko/mod/is/cygwin.md) | Cygwin에서 실행 중인지 확인 (OSTYPE 및 uname -o 검사) |
| [x is msys](/ko/mod/is/msys.md) | MSYS/MinGW 환경에서 실행 중인지 확인 |
| [x is gitbash](/ko/mod/is/gitbash.md) | Git Bash에서 실행 중인지 확인 (MSYS + Git 전용 변수 기준) |
| [x is termux](/ko/mod/is/termux.md) | Termux에서 실행 중인지 확인 (PREFIX 및 /data/data/com.termux 검사) |
| [x is ish](/ko/mod/is/ish.md) | iSH에서 실행 중인지 확인 (iOS의 Alpine Linux) |
| [x is suitable_pkg](/ko/mod/is/suitable_pkg.md) | 환경이 패키지 설치에 적합한지 확인 |
| [x is suitable_advise_env](/ko/mod/is/suitable_advise_env.md) | 환경이 advise를 지원하는지 확인 (interactive+TTY+TERM 필요) |
| [x is suitable_advise_repl](/ko/mod/is/suitable_advise_repl.md) | 환경이 advise REPL 기능을 지원하는지 확인 |
