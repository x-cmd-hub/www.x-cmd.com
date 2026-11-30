---
url: /ko/mod/mirror/cargo.md
---
# x mirror cargo

Rust 개발용 cargo 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror cargo current](#x-mirror-cargo-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror cargo set](#x-mirror-cargo-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror cargo unset](#x-mirror-cargo-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror cargo ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror cargo ls
```

### x mirror cargo current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror cargo current
```

### x mirror cargo set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror cargo set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror cargo unset

소스를 원래 공식 소스로 되돌립니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | 사용 가능한 롤백 소스를 나열합니다 |


### x mirror cargo unset ls

사용 가능한 롤백 소스를 나열합니다


- **사용법**:

```sh
x mirror cargo unset ls
```