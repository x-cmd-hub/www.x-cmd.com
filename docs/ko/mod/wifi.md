---
url: /ko/mod/wifi.md
---
# x wifi

WiFi 도구: 여러 모드(x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect 등), 크로스 플랫폼, TTY 색상 출력


::: tip 여러 모드를 지원하는 WiFi 도구:
- "x wifi" (기본값 = sum): 인터페이스 하드웨어 정보 + 사용 가능한 모든 네트워크 테이블
- "x wifi info": WiFi 어댑터 하드웨어 정보 (카드 유형, MAC, 펌웨어, PHY 모드)
- "x wifi stat": 사용 가능한 모든 네트워크의 간결한 테이블 (현재 + 스캔됨),

  현재 네트워크는 * 로 표시, "x disk stat" 과 동일
- "x wifi scan": 주변 네트워크를 스캔하고 SAVED 열에 알려진 네트워크 표시
- "x wifi connect": WiFi 네트워크에 연결
- "x wifi enable/disable": WiFi 켜기/끄기
- "x wifi prefer": 저장된/선호 네트워크 관리

크로스플랫폼(macOS/Linux/Windows)으로 TTY 색상 지원.
:::


## 예시

예제: 전체 WiFi 개요 표시 (info + 네트워크 테이블)

```sh
x wifi
```

예제: 캐시 강제 새로고침, WiFi 정보 다시 가져오기

```sh
x wifi info --fresh
```

예제: 사용 가능한 모든 네트워크 테이블 표시

```sh
x wifi stat
```

예제: 주변 WiFi 네트워크 스캔

```sh
x wifi scan
```

예제: 보안 네트워크에 연결

```sh
x wifi connect MyNetwork mypassword
```

예제: 저장된 네트워크 나열

```sh
x wifi prefer ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x wifi sum](/ko/mod/wifi/sum.md) | 전체 WiFi 개요 표시 ( "x wifi" 단독 실행과 동일). |
| [x wifi info](/ko/mod/wifi/info.md) | WiFi 어댑터 하드웨어 정보. --simple 사용 시 인터페이스/카드/MAC/상태만 표시. |
| [x wifi stat](/ko/mod/wifi/stat.md) | 사용 가능한 모든 네트워크의 간결한 테이블. 신호 색상: 녹색/청록/노랑/빨강. |
| [x wifi scan](/ko/mod/wifi/scan.md) | 주변 네트워크 스캔. SSID, PHY, 채널, 보안, SAVED (*=알려짐), 신호 표시. |
| [x wifi connect](/ko/mod/wifi/connect.md) | SSID로 WiFi에 연결. 보안 네트워크는 비밀번호를 제공하세요. |
| [x wifi enable](/ko/mod/wifi/enable.md) | WiFi 켜기. |
| [x wifi disable](/ko/mod/wifi/disable.md) | WiFi 끄기. |
| [x wifi prefer](/ko/mod/wifi/prefer.md) | 저장된 네트워크 관리. ls: 목록, forget &lt;SSID&gt;: 제거. |
