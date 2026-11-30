---
url: /ko/mod/wttr.md
---
# x wttr

wttr 는 wttr.in 을 통해 임의의 위치에 대한 실시간 날씨 정보와 3일 예보를 가져오는 일기 예보 모듈입니다. 도시, 공항(IATA 코드), GPS 좌표, 지역 번호를 지원합니다. 달의 위상도 볼 수 있고 온도와 풍속의 단위를 사용자 지정할 수 있습니다.

## 예시

예: 현재 위치의 날씨 보기

```sh
x wttr
```

예: 중산시의 날씨 보기

```sh
x wttr zhongshan
```

예: 베이징의 날씨 보기

```sh
x wttr Beijing
```

예: 현재 달의 위상 보기

```sh
x wttr moon
```

예: 특정 날짜의 달 위상 보기

```sh
x wttr moon@2024-01-01
```

예: 대화형 앱에서 날씨 보기

```sh
x wttr --app
```

예: 오늘의 날씨 보기(간단 형식)

```sh
x wttr --api "?1n"
```

예: 미터법 단위로 날씨 보기

```sh
x wttr --unit m
```

예: 미국 단위로 날씨 보기

```sh
x wttr --unit u
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x wttr :help](/ko/mod/wttr/:help.md) | wttr.in 공식 도움말 문서 보기 |
| [x wttr --app](/ko/mod/wttr/--app.md) | 현재 위치의 일기 예보 표시 |
| [x wttr --api](/ko/mod/wttr/--api.md) | 지정된 매개변수 제공 |
| [x wttr --unit](/ko/mod/wttr/--unit.md) | 온도와 풍속 단위를 전체 설정; 기본값은 adapt(자동 감지) 매개변수 사용 |
