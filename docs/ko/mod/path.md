---
url: /ko/mod/path.md
---
# x path

PATH 변수를 관리하는 명령줄 도구

## 예시

예제: 대화형 app을 사용하여 PATH 디렉터리 보기

```sh
x path
```

예제: PATH 맨 앞에 디렉터리 추가

```sh
x path unshift /usr/bin
```

예제: PATH 끝에 디렉터리 추가

```sh
x path push /usr/local/bin
```

예제: PATH에서 중복된 디렉터리 제거

```sh
x path uniq
```

예제: PATH에서 /bin 디렉터리 제거

```sh
x path rm /bin
```

예제: PATH에서 마지막 디렉터리 제거

```sh
x path pop
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x path ls](/ko/mod/path/ls.md) | PATH 변수로 도입된 파일 디렉터리 목록 표시 |
| [x path unshift](/ko/mod/path/unshift.md) | PATH 변수 맨 앞에 새 디렉터리 추가 |
| [x path push](/ko/mod/path/push.md) | PATH 변수 끝에 새 파일 디렉터리 추가 |
| [x path uniq](/ko/mod/path/uniq.md) | PATH 변수에서 중복된 디렉터리 제거 |
| [x path pop](/ko/mod/path/pop.md) | PATH 변수의 마지막 디렉터리 제거 |
| [x path rm](/ko/mod/path/rm.md) | PATH 변수로 도입된 파일 디렉터리 제거 |
