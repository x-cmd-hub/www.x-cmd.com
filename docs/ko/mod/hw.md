---
url: /ko/mod/hw.md
---
# x hw

하드웨어 주변기기 도구, 3가지 모드: x hw(기본값 = sum), x hw info, x hw ls, x hw --fresh. 크로스 플랫폼(macOS/Linux) 지원, TTY 색상 출력 지원.

## 예시

예제: 주변기기 전체 개요 표시 (주변기기 + 네트워크)

```sh
x hw
```

예제: 상세 주변기기 정보 표시

```sh
x hw info
```

예제: 모든 주변기기를 간결한 테이블로 나열

```sh
x hw ls
```

예제: 캐시 강제 새로고침 후 개요 표시

```sh
x hw --fresh
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hw sum](/ko/mod/hw/sum.md) | 기본 하위 명령 (x hw 단독 실행과 동일). 주변기기 개요 테이블을 표시한 다음 네트워크 인터페이스 테이블을 표시합니다. |
| [x hw info](/ko/mod/hw/info.md) | key:value 형식으로 상세 주변기기 정보를 표시합니다. 섹션: Bluetooth, Audio, Camera, Card Reader, Battery, Thunderbolt, HID. |
| [x hw ls](/ko/mod/hw/ls.md) | TYPE, DEVICE, DETAIL 열이 있는 간결한 장치 테이블을 표시합니다. |
