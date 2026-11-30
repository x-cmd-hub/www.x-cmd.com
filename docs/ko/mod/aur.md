---
url: /ko/mod/aur.md
---
# x aur

`x aur`은 Arch Linux 사용자를 위해 설계된 AUR 도우미 도구입니다. fzf와 결합해 매끄러운 대화형 UI를 제공하여 패키지를 직관적으로 필터링하고 선택할 수 있습니다.

또한 인기 패키지 순위 조회(top)와 패키지 인기도 분석(stat) 기능을 제공하여 AUR에서 품질 높고 인기 있는 애플리케이션을 빠르게 찾을 수 있도록 돕습니다.

## 예시

fzf를 사용해 패키지 목록을 대화형으로 검색하고 확인 ('x aur fz'와 동일)

```sh
x aur
```

'x-cmd' 패키지의 자세한 정보 보기

```sh
x aur info x-cmd
```

AUR에서 가장 인기 있는 상위 200개 애플리케이션 보기

```sh
x aur top 200
```

패키지를 TSV (탭으로 구분된 값) 형식으로 나열하기

```sh
x aur ls --csv
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x aur fz](/ko/mod/aur/fz.md) | fzf를 사용해 패키지 목록을 대화형으로 검색하고 확인 |
| [x aur info](/ko/mod/aur/info.md) | 패키지에 대한 자세한 정보 보기 |
| [x aur ls](/ko/mod/aur/ls.md) | 패키지 목록 보기 |
| [x aur top](/ko/mod/aur/top.md) | 가장 인기 있는 패키지 나열 (기본적으로 1000개 표시) |
| [x aur update](/ko/mod/aur/update.md) | AUR 패키지 목록 업데이트 |
| [x aur stat](/ko/mod/aur/stat.md) | AUR 패키지 인기도 분포를 구간별로 분석하고 표시합니다. 가장 높은 인기도 값과 각 구간 내 패키지 수가 포함됩니다 |
