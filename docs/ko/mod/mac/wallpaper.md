---
url: /ko/mod/mac/wallpaper.md
---
# x mac wallpaper

데스크톱 배경화면 관리

## 예시

데스크톱 1에서 사용 중인 배경화면을 확인합니다

```sh
x mac wallpaper info 1
```

현재 데스크톱의 배경화면을 "$HOME/xcmd.png"의 이미지로 교체합니다

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | 지정한 데스크톱의 배경화면 경로를 조회합니다 (기본값 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | 지정된 파일 경로의 이미지로 데스크톱 배경화면을 설정합니다 (전체 화면 모드가 아닌 상태여야 합니다) |


### x mac wallpaper info

지정한 데스크톱의 배경화면 경로를 조회합니다 (기본값 1)


- **사용법**:

```sh
x mac wallpaper info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 데스크톱 번호 |


### x mac wallpaper set

지정된 파일 경로의 이미지로 데스크톱 배경화면을 설정합니다 (전체 화면 모드가 아닌 상태여야 합니다)


- **사용법**:

```sh
x mac wallpaper set <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 경로 |
| `#2` | 데스크톱 번호 (기본값은 현재 데스크톱) |
