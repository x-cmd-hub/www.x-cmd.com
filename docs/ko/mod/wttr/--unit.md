---
url: /ko/mod/wttr/--unit.md
---
# x wttr --unit

온도와 풍속 단위를 전체 설정; 기본값은 adapt(자동 감지) 매개변수 사용

## 예시

서버가 요청 주소에 따라 적절한 단위를 사용합니다

```sh
x wttr --unit adapt
```

풍속은 시간당 킬로미터로 측정되며 온도는 섭씨로 표시됩니다

```sh
x wttr --unit metric
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | 서버가 요청 주소에 따라 적절한 단위를 사용합니다 |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | 풍속은 시간당 마일로 측정되며 온도는 화씨로 표시됩니다 |
| [x wttr --unit metric](#x-wttr-unit-metric) | 풍속은 시간당 킬로미터로 측정되며 온도는 섭씨로 표시됩니다 |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | 풍속은 초당 미터로 측정되며 온도는 섭씨로 표시됩니다 |


### x wttr --unit adapt

서버가 요청 주소에 따라 적절한 단위를 사용합니다


- **사용법**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

풍속은 시간당 마일로 측정되며 온도는 화씨로 표시됩니다


- **사용법**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

풍속은 시간당 킬로미터로 측정되며 온도는 섭씨로 표시됩니다


- **사용법**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

풍속은 초당 미터로 측정되며 온도는 섭씨로 표시됩니다


- **사용법**:

```sh
x wttr --unit METRIC
```