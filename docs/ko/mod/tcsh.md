---
url: /ko/mod/tcsh.md
---
# x tcsh

tcsh는 본질적으로 프로그래밍 가능한 명령줄 완성, 명령줄 편집 및 몇 가지 다른 기능을 갖춘 C 셸입니다.

이 모듈은 주로 tcsh에서 x-cmd 도구 모음을 호출하기 위한 지원을 제공하며, @gpt 및 ChatGPT와 대화하고 LLM으로 tcsh 명령을 생성하는 등의 기능을 추가합니다.

## 예시

$HOME/.tcshrc 파일을 수정하여 x-cmd 도구 모음(x 명령, c 명령, @gpt, 쉼표 명령 등)을 tcsh 환경에 도입합니다.

```sh
x tcsh setup
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | x-cmd를 tcsh 환경에 주입 |


### x tcsh setup

x-cmd를 tcsh 환경에 주입


- **사용법**:

```sh
x tcsh setup|--setup
```