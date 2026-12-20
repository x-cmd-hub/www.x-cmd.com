---
url: /ko/mod/usb.md
---
# x usb

USB 도구: 세 가지 모드(x usb, x usb info, x usb ls), 크로스 플랫폼, TTY 색상 출력


::: tip 세 가지 모드를 지원하는 USB 도구:
- "x usb" (기본값 = sum): 상세 장치 정보 + 간결한 장치 테이블
- "x usb info": key:value 형식의 상세 USB 장치 정보

  (이름, 벤더, 일련번호, 속도, 제품 ID, 벤더 ID, 장치 버전, 위치)
- "x usb ls": 간결한 장치 테이블 (DEVICE, VENDOR, SPEED, SERIAL)

크로스플랫폼(macOS/Linux)으로 TTY 색상 지원.

속도는 읽기 쉬운 레이블로 표시: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2).
:::


## 예시

예제: 전체 USB 개요 표시 (info + ls 테이블)

```sh
x usb
```

예제: USB 장치 정보만 표시

```sh
x usb info
```

예제: 간결한 테이블로 USB 장치 나열

```sh
x usb ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x usb sum](/ko/mod/usb/sum.md) | 전체 USB 개요 표시 (x usb와 동일). |
| [x usb info](/ko/mod/usb/info.md) | key:value 형식으로 상세 USB 장치 정보 표시. |
| [x usb ls](/ko/mod/usb/ls.md) | 간결한 USB 장치 테이블 표시. |
