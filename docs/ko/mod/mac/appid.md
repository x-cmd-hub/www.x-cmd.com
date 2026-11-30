---
url: /ko/mod/mac/appid.md
---
# x mac appid

/Applications 디렉터리에 설치된 모든 애플리케이션과 App ID를 나열합니다

## 예시

/Applications 디렉터리에 설치된 애플리케이션을 나열합니다

```sh
x mac appid ls
```

Docker Desktop의 App ID를 찾습니다

```sh
x mac appid get Docker.app
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | 모든 애플리케이션의 App ID를 나열합니다 |
| [x mac appid get](#x-mac-appid-get) | 지정된 애플리케이션의 App ID를 조회합니다 |


### x mac appid ls

모든 애플리케이션의 App ID를 나열합니다


- **사용법**:

```sh
x mac appid ls
```

### x mac appid get

지정된 애플리케이션의 App ID를 조회합니다


- **사용법**:

```sh
x mac appid get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 애플리케이션 이름 |
