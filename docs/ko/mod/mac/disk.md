---
url: /ko/mod/mac/disk.md
---
# x mac disk

디스크 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | 디스크 목록 표시 |
| [x mac disk info](#x-mac-disk-info) | 디스크 정보 확인 |
| [x mac disk eject](#x-mac-disk-eject) | 제거 가능한 모든 디스크 꺼내기 |
| [x mac disk fs](#x-mac-disk-fs) | MacOS 운영체제가 지원하는 파일 시스템 유형 나열 |


### x mac disk list

디스크 목록 표시


- **사용법**:

```sh
x mac disk list|ls
```

### x mac disk info

디스크 정보 확인


- **사용법**:

```sh
x mac disk info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 디스크 식별자, 예: /dev/disk0 |


### x mac disk eject

제거 가능한 모든 디스크 꺼내기


- **사용법**:

```sh
x mac disk eject
```

### x mac disk fs

MacOS 운영체제가 지원하는 파일 시스템 유형 나열


- **사용법**:

```sh
x mac disk fs
```