---
url: /ko/mod/bwh/iso.md
---
# x bwh iso

VPS의 ISO 이미지를 관리합니다.

## 예시

설치된 이미지 정보를 보고하고 제공합니다

```sh
x bwh iso
```

현재 설치된 이미지 정보를 본다

```sh
x bwh iso current
```

부팅할 ISO 이미지를 ubuntu-20.04-x86_64 로 설정합니다

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | 현재 미러 정보를 본다 |
| [x bwh iso ls](#x-bwh-iso-ls) | 사용 가능한 OS 목록을 본다 |
| [x bwh iso unmount](#x-bwh-iso-unmount) | ISO 이미지를 제거하고 VM이 기본 저장소에서 부팅하도록 설정한다 |
| [x bwh iso mount](#x-bwh-iso-mount) | 부팅할 ISO 이미지를 설정한다 |


### x bwh iso current

현재 미러 정보를 본다


- **사용법**:

```sh
x bwh iso current
```

### x bwh iso ls

사용 가능한 OS 목록을 본다


- **사용법**:

```sh
x bwh iso ls
```

### x bwh iso unmount

ISO 이미지를 제거하고 VM이 기본 저장소에서 부팅하도록 설정한다


- **사용법**:

```sh
x bwh iso unmount
```

### x bwh iso mount

부팅할 ISO 이미지를 설정한다


- **사용법**:

```sh
x bwh iso mount
```