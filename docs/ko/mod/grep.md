---
url: /ko/mod/grep.md
---
# x grep

grep은 파일 또는 표준 입력에서 특정 패턴과 일치하는 줄을 검색하는 데 사용되는

강력한 텍스트 검색 도구입니다. 이 모듈은 fzf를 활용하여 grep에 대화형 앱을 제공하여

명령 결과를 실시간으로 확인할 수 있게 합니다.

## 예시

예: 대화형 앱을 실행하여 현재 디렉터리 검색

```sh
x grep
```

예: fzf 대화형 검색 사용

```sh
x grep --fz
```

예: 파이프에서 데이터를 받아 대화형으로 검색

```sh
x ascii | x grep
```

예: 지정된 디렉터리 검색

```sh
x grep --fzfapp ~/.x-cmd.root
```

예: grep 명령을 직접 실행

```sh
x grep --cmd "pattern" file.txt
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x grep --fz](/ko/mod/grep/--fz.md) | fzf를 활용하여 grep에 대화형 앱을 제공 |
| [x grep --cmd](/ko/mod/grep/--cmd.md) | grep 명령을 직접 실행 |
