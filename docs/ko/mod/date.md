---
url: /ko/mod/date.md
---
# x date

현재 시각 가져오기, 시간 형식 변환, 시간 차이 계산


::: tip 기본적으로 현재 시각을 ISO 형식으로 출력합니다 (x date dump 와 동일)
--&lt;fmt&gt; 을 생략하면 ISO 를 사용하고, &lt;timestamp&gt; 를 생략하면 현재 시각을 사용합니다

초/밀리초/소수 타임스탬프를 지원합니다 (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
개발자는 효율성을 위해 timestamp_ 를 사용할 수 있습니다
:::


## 예시

예: 현재 시각을 ISO 로 출력 (dump 기본 동작)

```sh
x date dump
```

예: 파일명에 적합한 문자열 형식

```sh
x date dump --str
```

예: UTC 단축 ID

```sh
x date dump --vlid
```

예: 타임스탬프를 ISO 로 변환 (초/밀리초/소수 지원)

```sh
x date dump --iso 1743038674
```

예: strftime 스타일의 사용자 지정 형식으로 출력

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

예: 현재 타임스탬프 (초) 가져오기

```sh
x date timestamp
```

예: ISO 시간 문자열을 타임스탬프로 변환

```sh
x date timestamp '2026-03-27 12:00:00'
```

예: 날짜 문자열을 타임스탬프로 변환

```sh
x date iso2ts '2026-03-27'
```

예: vlid 단축 ID 를 타임스탬프로 변환

```sh
x date vlid2ts '260327_092434'
```

예: 두 날짜 사이의 일수 계산

```sh
x date diff '2026-01-01' '2026-03-27'
```

예: 지정한 날짜부터 오늘까지의 간격 계산

```sh
x date diff '2026-03-27'
```

예: 두 epoch 간의 차이(초) 계산

```sh
x date minus 1743038674 1743000000
```

예: 시간 차이를 사람이 읽기 쉬운 형식으로 표시

```sh
x date minus --human 1743038674 1743000000
```

예: 일수로 나타낸 차이 계산

```sh
x date minus --day 1743038674 1743000000
```

예: 두 날짜 문자열의 차이 구하기

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

예: ISO 시간 문자열을 타임스탬프로 파싱

```sh
x date parse '2026-03-27T09:24:34+0800'
```

예: 사용자 지정 fmt 로 시간 문자열 파싱

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x date dump](/ko/mod/date/dump.md) | 현재 시각 또는 타임스탬프를 지정 형식으로 출력합니다 (--&lt;fmt&gt; 을 생략하면 ISO 형식) |
| [x date timestamp](/ko/mod/date/timestamp.md) | 현재 타임스탬프 (초) 를 가져오거나 시간 문자열을 타임스탬프로 변환 (다양한 ISO 형식 지원) |
| [x date timestamp_](/ko/mod/date/timestamp_.md) | 현재 타임스탬프를 변수 x_ 에 저장하거나 시간 문자열을 타임스탬프로 변환 (출력하지 않는 형태) |
| [x date iso2ts](/ko/mod/date/iso2ts.md) | ISO 형식의 시간 문자열을 타임스탬프 (초) 로 변환 |
| [x date vlid2ts](/ko/mod/date/vlid2ts.md) | vlid 형식 (YYMMDD_hhmmss) 문자열을 타임스탬프 (초) 로 변환 |
| [x date parse](/ko/mod/date/parse.md) | 형식이 지정된 시간 문자열을 epoch 타임스탬프로 파싱 (기본 fmt='%Y-%m-%dT%H:%M:%S%z', 오프셋이 없으면 시스템 시간대 사용) |
| [x date diff](/ko/mod/date/diff.md) | 두 날짜 사이의 일수 계산 (인자가 하나면 오늘까지의 간격을 계산합니다) |
| [x date minus](/ko/mod/date/minus.md) | 두 시각의 차이를 계산합니다 (초, 사람이 읽기 쉬운 시간, 일수로 출력). epoch 초 또는 날짜 문자열을 받습니다. 인자가 하나면 현재 시각과의 간격을 계산합니다 |
