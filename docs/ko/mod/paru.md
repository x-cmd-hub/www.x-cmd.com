---
url: /ko/mod/paru.md
---
# x paru

`x paru`는 Arch Linux 사용자를 위해 설계된 AUR 헬퍼 `paru`의 기능 확장 도구입니다.

강력한 대화형 퍼지 검색 도구인 `fzf`를 통합하여 패키지를 찾고 선택하고 설치하는 과정을 크게 단순화합니다.

`paru`의 주요 기능을 `ls`(설치된 패키지 목록) 및 `info`(패키지 상세 정보) 같은 더 직관적인 하위 명령으로 정리하여 더 효율적이고 사용자 친화적인 패키지 관리 경험을 제공합니다.

## 예시

fzf 를 대화형 UI 로 사용하여 설치할 애플리케이션을 선택합니다

```sh
x paru fz
```

'x-cmd' 패키지의 상세 정보 보기

```sh
x paru info x-cmd
```

패키지 목록 보기

```sh
x paru ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x paru fz](/ko/mod/paru/fz.md) | fzf 를 대화형 UI 로 사용하여 설치할 애플리케이션을 선택합니다 |
| [x paru ls](/ko/mod/paru/ls.md) | 패키지 목록 보기 |
| [x paru info](/ko/mod/paru/info.md) | 패키지에 대한 상세 정보 보기 |
