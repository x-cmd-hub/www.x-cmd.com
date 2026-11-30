---
url: /ko/mod/uuid.md
---
# x uuid

UUID(범용 고유 식별자)를 생성합니다. UUIDv4 및 UUIDv7 형식을 지원합니다. UUIDv7은 시간순(RFC 9562, 2024)이므로 자연스럽게 정렬할 수 있으며, UUIDv4보다 데이터베이스 인덱스 지역성이 좋습니다.


::: tip
이 모듈은 `x rand uuid`에서 분리되었습니다(v0.8.13부터). 이제 `x rand uuid`는 `x uuid`로 연결됩니다
:::

::: tip
더 강한 난수성과 타임스탬프 은닉이 필요하면 v4(`x uuid get`)를 사용하고, 로깅이나 정렬처럼 순서가 필요한 상황에서는 v7을 사용하세요
:::


## 예시

예제: UUID 생성

```sh
x uuid
```

예제: UUID 생성(먼저 시스템 명령을 사용하고 없으면 pv4로 대체)

```sh
x uuid get
```

예제: UUIDv7 생성(시스템 UUID 난수와 현재 v7 타임스탬프 사용)

```sh
x uuid v7
```

예제: UUIDv4 생성(먼저 시스템 명령을 사용하고 없으면 urandom으로 대체)

```sh
x uuid v4
```

예제: UUIDv7에서 밀리초 타임스탬프 추출

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x uuid get](/ko/mod/uuid/get.md) | UUID 생성(먼저 시스템 uuid/uuidgen 명령을 사용하고 없으면 pv4로 대체) |
| [x uuid v4](/ko/mod/uuid/v4.md) | UUIDv4 생성(먼저 시스템 명령을 사용하고 없으면 urandom 기반 순수 생성으로 대체) |
| [x uuid pv4](/ko/mod/uuid/pv4.md) | 순수 UUIDv4 생성(/dev/urandom 사용, 시스템 uuid/uuidgen에 의존하지 않음) |
| [x uuid v7](/ko/mod/uuid/v7.md) | UUIDv7 생성(RFC 9562 시간순 형식).

시스템 UUID 난수 소스(/proc/sys/kernel/random/uuid 또는 uuid/uuidgen 명령)와 현재 v7 타임스탬프를 결합합니다.

시스템 UUID 소스를 사용할 수 없으면 순수 UUIDv7(pv7) 생성으로 대체합니다. |
| [x uuid pv7](/ko/mod/uuid/pv7.md) | 순수 UUIDv7 생성(/dev/urandom 사용, 시스템 uuid/uuidgen에 의존하지 않음) |
| [x uuid parsev7](/ko/mod/uuid/parsev7.md) | UUIDv7 문자열에 인코딩된 밀리초 Unix 타임스탬프를 추출 |
