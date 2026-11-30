---
url: /ko/mod/theme/use.md
---
# x theme use

명령줄 프롬프트 테마를 전역으로 사용

## 예시

'robby' 테마를 프롬프트 테마로 사용하고 설정

```sh
x theme use robby
```

현재 vscode 세션에서 'robby' 명령줄 테마를 사용하도록 설정

```sh
x theme use --vscode robby
```

세션이 시작될 때 무작위 테마를 사용하고 설정

```sh
x theme use random
```

"ys,ya,vitesse" 범위에서 무작위 테마를 사용하고 설정

```sh
x theme use random "ys,ya,vitesse"
```

## 사용법

```sh
x theme use <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 테마 이름 |
