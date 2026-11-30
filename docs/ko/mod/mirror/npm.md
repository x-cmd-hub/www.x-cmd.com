---
url: /ko/mod/mirror/npm.md
---
# x mirror npm

Javascript/Typescript 개발용 npm 미러 설정

## 예시

사용 가능한 npm 미러 소스를 나열합니다

```sh
x mirror npm ls
```

npm이 현재 사용하는 미러 소스의 URL 가져오기

```sh
x mirror npm current
```

npm이 Alibaba Cloud 미러 소스를 사용하도록 설정합니다

```sh
x mirror npm set npmmirror
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror npm set](#x-mirror-npm-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror npm current](#x-mirror-npm-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror npm unset](#x-mirror-npm-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror npm ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror npm ls
```

### x mirror npm set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror npm set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror npm current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror npm current
```

### x mirror npm unset

소스를 원래 공식 소스로 되돌립니다


- **사용법**:

```sh
x mirror npm unset
```