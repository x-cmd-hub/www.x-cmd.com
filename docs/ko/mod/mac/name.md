---
url: /ko/mod/mac/name.md
---
# x mac name

기기 이름 관리

## 예시

현재 macOS 기기 이름 정보를 조회합니다

```sh
x mac name get
```

기기 이름을 "MyMac"으로 설정합니다

```sh
x mac name set MyMac
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | 현재 호스트 이름 정보(컴퓨터 이름, 호스트 이름, 로컬 호스트 이름 등)를 조회합니다 |
| [x mac name set](#x-mac-name-set) | macOS 기기 이름을 설정합니다. 컴퓨터 이름, 호스트 이름, 로컬 호스트 이름 및 NetBIOS 이름에 적용됩니다 |


### x mac name get

현재 호스트 이름 정보(컴퓨터 이름, 호스트 이름, 로컬 호스트 이름 등)를 조회합니다


- **사용법**:

```sh
x mac name get
```

### x mac name set

macOS 기기 이름을 설정합니다. 컴퓨터 이름, 호스트 이름, 로컬 호스트 이름 및 NetBIOS 이름에 적용됩니다


- **사용법**:

```sh
x mac name set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설정할 새 이름 |
