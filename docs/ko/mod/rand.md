---
url: /ko/mod/rand.md
---
# x rand

UUID, 정수, 부동 소수점, 문자열, 이메일 주소, IP 주소 등 무작위 데이터를 생성합니다

## 예시

예시: 0-32767 사이의 무작위 정수 생성

```sh
x rand
```

예시: 0-32767 사이의 무작위 정수 생성

```sh
x rand int
```

예시: 1-100 사이의 무작위 정수 생성

```sh
x rand int 1 100
```

예시: 0-100 사이에서 소수점 4자리 무작위 부동 소수점 생성

```sh
x rand float 0 100 4
```

예시: 무작위 숫자 6자리 생성

```sh
x rand digit 6
```

예시: UUID 생성

```sh
x rand uuid
```

예시: UUIDv7 형식 고유 식별자 생성

```sh
x rand uuidv7
```

예시: 16자 무작위 문자열 생성

```sh
x rand string 16
```

예시: 8자 무작위 문자열 5개 생성

```sh
x rand string 8 5
```

예시: 10자 무작위 알파벳 문자열 생성

```sh
x rand alpha 10
```

예시: 12자 무작위 영숫자 문자열 생성

```sh
x rand alphanum 12
```

예시: 무작위 소문자 8자 생성

```sh
x rand lower 8
```

예시: 무작위 대문자 8자 생성

```sh
x rand upper 8
```

예시: 무작위 이메일 주소 생성

```sh
x rand email
```

예시: 무작위 이메일 주소 5개 생성

```sh
x rand email 5
```

예시: 무작위 IP 주소 생성

```sh
x rand ip
```

예시: 무작위 IP 주소 10개 생성

```sh
x rand ip 10
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x rand uuid](/ko/mod/rand/uuid.md) | UUID(범용 고유 식별자) 생성 |
| [x rand uuidv7](/ko/mod/rand/uuidv7.md) | UUIDv7 형식의 고유 식별자 생성 |
| [x rand int](/ko/mod/rand/int.md) | 지정된 범위의 무작위 정수를 생성합니다 |
| [x rand float](/ko/mod/rand/float.md) | 지정된 범위의 무작위 부동 소수점을 생성합니다 |
| [x rand decimal](/ko/mod/rand/decimal.md) | 0-1 사이의 무작위 소수를 생성합니다 |
| [x rand digit](/ko/mod/rand/digit.md) | 지정된 길이의 무작위 숫자 문자열을 생성합니다 |
| [x rand string](/ko/mod/rand/string.md) | 무작위 문자열 생성(문자, 숫자, 특수문자 포함) |
| [x rand alpha](/ko/mod/rand/alpha.md) | 무작위 알파벳 문자열을 생성합니다 |
| [x rand alphanum](/ko/mod/rand/alphanum.md) | 무작위 영숫자 문자열을 생성합니다 |
| [x rand lower](/ko/mod/rand/lower.md) | 무작위 소문자 알파벳 문자열을 생성합니다 |
| [x rand upper](/ko/mod/rand/upper.md) | 무작위 대문자 알파벳 문자열을 생성합니다 |
| [x rand email](/ko/mod/rand/email.md) | 무작위 이메일 주소를 생성합니다 |
| [x rand ip](/ko/mod/rand/ip.md) | 무작위 IPv4 주소를 생성합니다 |
