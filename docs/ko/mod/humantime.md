---
url: /ko/mod/humantime.md
---
# x humantime

초와 사람이 읽기 쉬운 시간 형식 사이를 변환합니다.

입력 유형을 자동으로 감지합니다(정수는 읽기 쉬운 형식으로, 문자열은 초로 변환).

캐시 만료 시간 계산, 지속 시간 표시 등에 자주 사용됩니다.



시간 단위: d(일), h(시간), m(분), s(초)


::: tip **자동 모드**: 시간을 직접 입력하면 유형이 자동 감지됩니다
- 정수(예: 3600) → 읽기 쉬운 형식(1h)
- 문자열(예: 2h30m) → 초(9000)



**명시적 하위 명령**: fromsec, tosec, toms, in, auto

**내부 함수**: fromsec_, tosec_ (x_ 변수를 반환하며 출력하지 않음)



**단위 규칙**:
- d(일) h(시간) m(분) s(초) — 모두 소문자이며, `m`은 *항상* 분입니다(`x sleep 1m`이 그렇게 규정)
- 월은 `tosec_`에서 지원되지 않습니다 — 월은 달력의 의미입니다(28/29/30/31일 + 윤년 2월 29일). 고정된 초로 환산하는 것은 거짓말입니다
- 연도(`y`)도 마찬가지로 `tosec_`에서 지원되지 않습니다
- 달력 분해에는 내부 함수 `tovar__`를 사용하세요. 월은 2자 `mo`를 쓰고 strftime의 `m`/`M`을 **빌려 쓰지 마세요** — strftime은 *형식* 명세(`%m` = "특정 시점의 월 번호")이지 *단위* 명세(`1m` = "1개월 기간")가 아닙니다. 문자를 빌려 쓰는 것은 범주 오류입니다
:::


## 예시

예: 3600초를 읽기 쉬운 형식으로 변환(자동 감지)

```sh
x humantime 3600
```

예: 2h30m을 초로 변환(자동 감지)

```sh
x humantime 2h30m
```

예: fromsec 하위 명령을 명시적으로 사용해 변환

```sh
x humantime fromsec 86400
```

예: 1일 12시간을 초로 변환

```sh
x humantime tosec 1d12h
```

예: 240초가 5분 이내인지 확인(종료 코드 0이면 범위 안)

```sh
x humantime in 5m 240
```

예: 인자가 없을 때 현재 타임스탬프(EPOCHSECONDS)를 사용

```sh
x humantime
```

예: 소수 초 지원(3661.5초 = 1h1m1.5초)

```sh
x humantime 3661.5
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x humantime fromsec](/ko/mod/humantime/fromsec.md) | 초를 읽기 쉬운 형식으로 변환(예: 3600 → 1h) |
| [x humantime tosec](/ko/mod/humantime/tosec.md) | 읽기 쉬운 형식을 초로 변환(기본은 정수, --decimal로 소수점 표시) |
| [x humantime toms](/ko/mod/humantime/toms.md) | 읽기 쉬운 형식을 밀리초로 변환(예: 2h30m → 9000000) |
| [x humantime in](/ko/mod/humantime/in.md) | 주어진 초가 지정된 시간 범위 안에 있는지 확인 |
| [x humantime auto](/ko/mod/humantime/auto.md) | 입력 유형을 자동 감지하고 변환(기본 하위 명령) |
