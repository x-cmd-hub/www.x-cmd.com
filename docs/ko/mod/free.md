---
url: /ko/mod/free.md
---
# x free

메모리 개요 + 메모리 사용량 상위 10개 프로세스 표시 (기본적으로 스마트 그룹화). Linux는 PSS를 사용해 공유 메모리 중복 계산을 방지하고, macOS는 footprint로 정확한 메모리 사용량을 구함


::: tip 【Linux 메모리 모델】
기본 방정식:

  total = used + free + buff/cache



각 열의 의미:

  total     : 전체 물리 메모리

  used      : 사용된 메모리 (= total - free - buff/cache)

  free      : 완전히 비어 있는 메모리

  shared    : tmpfs/shm 공유 메모리 (buff/cache의 부분집합, 보통 회수 불가)

  buff/cache: 파일 캐시 페이지 (회수 가능하나 공유 부분은 보통 회수 불가)

  available : 추정 사용 가능 메모리 (≈ free + 회수 가능 캐시, 커널이 자동 계산)
:::

::: tip 【macOS 메모리 모델】
Detail 계층 필드:

  hardware   : 하드웨어 예약 (= hw.memsize - hw.memsize_usable)

  wired      : 커널 예약 (= Pages wired down), 스왑/압축 불가

  compressed : 압축된 데이터 (= Pages occupied by compressor)

  app        : 애플리케이션 작업 집합 (= Anonymous - purgeable)

  purgeable  : 회수 가능 캐시 (= Pages purgeable)

  cache      : 파일 캐시 (= File-backed pages)

  available  : 여유 메모리 (= Pages free + throttled, speculative 제외)



핵심 항등식 (Detail 계층 = vm_stat 계층):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【관련 도구】프로 수준 분석: x btop, x btm, x ps; 원시 데이터: m mem, vm_stat
:::


## 예시

메모리 사용량 표시(사람이 읽기 쉬운 형식)

```sh
x free
```

CSV 형식으로 출력 (한 줄, 처리용)

```sh
x free --csv
```

TSV 형식으로 출력, 헤더 없음

```sh
x free --tsv --no-header
```

2초마다 새로 고침

```sh
x free -s 2
```

매초 새로 고침, 총 10회

```sh
x free -s 1 -c 10
```

메모리 개요 + 메모리 사용량 상위 5개 프로세스 표시

```sh
x free --top 5
```

그룹화 없이 각 프로세스를 개별 표시

```sh
x free --group none
```

프로세스 이름으로 그룹화

```sh
x free --group cmd
```

모든 프로세스 표시(개수 제한 없음)

```sh
x free --top all
```

이름이 chrome과 일치하는 프로세스만 표시

```sh
x free --filter chrome
```

여러 키워드 일치, 전부 표시

```sh
x free --filter "chrome|node" --top all
```

정밀 모드, 다중 프로세스 그룹에 대한 프로세스 간 메모리 중복 제거 (macOS, 느리지만 정확함)

```sh
x free --precise
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x free run](/ko/mod/free/run.md) | 메모리 사용량 표시 |
| [x free top](/ko/mod/free/top.md) | 메모리 사용량이 가장 많은 프로세스 표시 (--top과 동일) |
