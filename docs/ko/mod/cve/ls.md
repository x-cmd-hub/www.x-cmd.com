---
url: /ko/mod/cve/ls.md
---
# x cve ls

캐시된 모든 CVE 행을 스트리밍합니다. TTY면 fzf 선택기, 파이프면 TSV로 출력됩니다. 今年·작년 파일이 오래되면(&gt;1시간) 자동으로 갱신합니다.

## 예시

자동: stdout 가 TTY 면 fzf 선택기, 파이프면 원본 TSV. 금년과 작년 파일이 1시간 이상 지났으면 자동 갱신

```sh
x cve ls
```

원본 TSV 강제 출력 (awk/grep/fzf --filter 로 파이프하기 좋음)

```sh
x cve ls --tsv
```

각 행을 사람이 읽기 좋은 블록으로 스트리밍

```sh
x cve ls --yml
```

각 행을 JSON 으로 스트리밍 (한 줄에 한 레코드)

```sh
x cve ls --json
```

각 행을 CSV 로 스트리밍

```sh
x cve ls --csv
```

깔끔한 고정폭 테이블 (머리글 + 정렬된 열)

```sh
x cve ls --table
```

대화형 fzf 선택기 강제 실행 (--yml 미리보기 패널 포함)

```sh
x cve ls fz
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | 대화형 fzf 선택기 (미리보기 패널 = x cve info --yml &lt;id&gt;) |


### x cve ls fz

대화형 fzf 선택기 (미리보기 패널 = x cve info --yml &lt;id&gt;)


- **사용법**:

```sh
x cve ls fz|--fz
```