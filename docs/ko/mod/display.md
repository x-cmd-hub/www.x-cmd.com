---
url: /ko/mod/display.md
---
# x display

네 가지 모드를 갖춘 디스플레이 도구:
- "x display" (기본값 = sum): 상세 디스플레이 정보 + 컴팩트한 디스플레이 표
- "x display info": key:value 형식의 상세 디스플레이 속성

  (이름, 유형, 해상도, 주사율, 연결, 일련번호, 제품/제조사 ID)
- "x display ls": 컴팩트한 표 (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": 실시간 디스플레이 상태 (밝기)

크로스 플랫폼 (macOS/Linux/Windows)이며 TTY 색상을 지원합니다.

데이터 소스:

  macOS — system_profiler SPDisplaysDataType (텍스트 + JSON)

  Linux — xrandr (/sys/class/drm 폴백 사용)

  Windows — wmic Win32_DesktopMonitor

## 예시

예시: 전체 디스플레이 개요 표시 (info + ls 표)

```sh
x display
```

예시: 디스플레이 세부 정보만 표시

```sh
x display info
```

예시: 캐시를 강제로 새로 고치고 디스플레이 정보를 다시 가져오기

```sh
x display info --fresh
```

예시: 컴팩트한 표로 디스플레이 목록 표시

```sh
x display ls
```

예시: 실시간 밝기 상태 표시

```sh
x display stat
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x display sum](/ko/mod/display/sum.md) | 전체 개요 표시 (x display 와 동일). |
| [x display info](/ko/mod/display/info.md) | 상세 디스플레이 속성을 key:value 형식으로 표시한다. |
| [x display ls](/ko/mod/display/ls.md) | 컴팩트한 디스플레이 표를 표시한다. |
| [x display stat](/ko/mod/display/stat.md) | 실시간 디스플레이 상태를 표시한다. |
