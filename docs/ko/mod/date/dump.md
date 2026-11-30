---
url: /ko/mod/date/dump.md
---
# x date dump

현재 시각 또는 타임스탬프를 지정 형식으로 출력합니다 (--&lt;fmt&gt; 을 생략하면 ISO 형식)

## 예시

예: 현재 시각을 ISO 로 출력 (dump 기본값)

```sh
x date dump
```

예: 현재 시각에 ISO 형식을 명시적으로 지정

```sh
x date dump --iso
```

예: UTC 0대 시간대의 ISO 형식

```sh
x date dump --iso0
```

예: 파일명에 적합한 문자열 형식

```sh
x date dump --str
```

예: 변수 이름 형식

```sh
x date dump --varname
```

예: UTC 변수 이름 형식 (시간대 오프셋 없음)

```sh
x date dump --varname0
```

예: UTC 단축 ID

```sh
x date dump --vlid
```

예: RFC 3339 형식으로 출력

```sh
x date dump --rfc
```

예: 이메일 헤더 형식 (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

예: strftime 스타일의 사용자 지정 형식으로 출력

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

예: Go 스타일 시간 형식으로 출력

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

예: 타임스탬프를 ISO 로 변환 (초/밀리초/소수 지원)

```sh
x date dump --iso 1743038674
```

예: 타임스탬프를 문자열 형식으로 변환

```sh
x date dump --str 1743038674
```

예: 타임스탬프를 변수 이름 형식으로 변환

```sh
x date dump --varname 1743038674
```

예: 타임스탬프를 UTC 단축 ID 로 변환

```sh
x date dump --vlid 1743038674
```

예: 출력할 때 시간대 오프셋 지정

```sh
x date dump --offset '+0000' --iso
```

예: 현재 시각에 1일을 더한 후 형식화

```sh
x date dump -v 1d --iso
```

예: 반대로 원시 epoch 초 출력

```sh
x date dump --second 1743038674
```

## 사용법

```sh
x date dump [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선택적 타임스탬프 (초/밀리초/소수). 생략하면 현재 시각을 사용합니다 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--iso` | ISO 형식 YYYY-MM-DDThh:mm:ss+tz |
| `--str` | 문자열 형식 YYYY-MM-DD_hh:mm:ss+tz (파일에 적합) |
| `--varname` | 변수 이름 형식 YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | UTC 단축 ID YYMMDD_hhmmss (가변 길이 ID) |
| `--rfc` | RFC 3339 형식 YYYY-MM-DD hh:mm:ss+tz (ISO 8601 호환, 공백 구분) |
| `--email` | 이메일 헤더 형식 (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | 사용자 지정 strftime 형식 문자열. %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% 지원 |
| `--go` | Go 스타일 시간 형식 (참고 2006-01-02 15:04:05 MST). 자동으로 --fmt 로 변환됩니다 |
| `--offset` | 시간대 오프셋을 명시적으로 지정 (예: +0800 / -0500 / +0000). 생략하면 시스템 시간대를 사용합니다 |
| `--second` | 반대로 원시 epoch 초를 출력합니다 (다른 --&lt;fmt&gt; 플래그는 날짜 문자열을 만듭니다) |
| `-v` | 시간 오프셋 적용 (humantime 단위: 1d/2h/30m/1y1mo 또는 단순 초), 이후 형식화 |
