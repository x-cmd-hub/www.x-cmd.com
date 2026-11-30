---
url: /ko/mod/termux/cookbook-3.md
---

# Termux API 를 효율적으로 쓰는 법

[Termux:API](https://github.com/termux/termux-api)는 Termux 가 Android 시스템 기능에 접근할 수 있는 인터페이스를 제공해, 사용자가 명령줄을 통해 기기 하드웨어의 일부 기능(배터리 정보, 진동, SMS, 텍스트 음성 변환(TTS))을 제어할 수 있게 합니다. 다만 기본 명령어가 다소 흩어져 있어 진입 장벽이 생깁니다.

`x-cmd` 는 이런 기능들을 캡슐화해 `m` 명령어 세트로 통합했습니다. 덕분에 관련 조작이 호출과 기억이 쉬워지고, 특히 새로운 사용자에게 편의성이 크게 좋아집니다.

## 사용 사례

### 📊 `m info`: Termux 시스템 환경 정보 가져오기

이 명령어는 Android 버전, CPU 아키텍처, 앱 권한, 패키지 버전 등 세부 정보를 종합적으로 보여 줘 한눈에 전체 상황을 파악할 수 있습니다. 진단, 디버깅, 피드백 제공에 잘 맞습니다.
```bash
m info
```
![info](/ko/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: 터미널에 말하게 하기

이 명령어는 시스템의 음성 엔진을 호출해 지정한 내용을 읽어 줍니다(기기가 TTS 를 지원해야 합니다).
```bash
m say "Hello, Termux user"
```
> 음성 알림, 인터랙티브 어시스턴트, 심지어 "말하는" 자동화 스크립트에 알맞습니다. 시스템이 음성 합성을 지원하기만 하면(대부분의 Android 기기에 기본 내장되어 있습니다) 소리 내어 읽을 수 있습니다!

### 💬 `m sms`: 터미널에서 SMS 제어하기

서드파티 앱 없이 명령줄로 SMS 메시지를 바로 읽고 보낼 수 있습니다:

```bash
m sms ls                    # 최근 SMS 메시지 읽기
m sms send -n <phone> "Hello"   # SMS 메시지 보내기
```

기본적으로 가장 최근 SMS 메시지 100개를 읽어, 구조가 분명하고 깔끔한 출력으로 보여 줍니다. 자동 백업, 콘텐츠 감시, 테스트 자동화 같은 시나리오에 적합합니다.
![sms](/ko/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: 배터리 상태 관리하기

실시간 배터리 상태를 확인합니다. `x-cmd` 는 현재 배터리 잔량, 충전 상태, 건강 상태, 전압 등의 정보를 구조화된 형식으로 보여 줍니다.

```bash
m battery
```

원격 모니터링, 배터리 부족 감지, 스크립트 트리거 시나리오에 유용합니다. 예를 들어 배터리 잔량이 15% 아래로 떨어지면 알림을 보내거나 명령어를 자동으로 실행하는 스크립트를 만들 수 있습니다.
![battery](/ko/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: 터미널에서 웹 페이지와 파일 열기

로컬 파일이나 온라인 링크를 열려면:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

웹 탐색만 간단히 하려면:
```bash
m br baidu.com
```

### 📳 `m vibrate`: 휴대폰 진동 제어하기

이 명령어는 휴대폰을 지정한 시간(밀리초)만큼 진동시키며, 기본값은 200ms 입니다.
```bash
m vibrate              # 기본값으로 200ms 동안 진동
m vibrate 1000         # 1초 동안 진동
m vibrate -f 3000      # 무음 모드라도 3초 동안 강제로 진동
```

## Termux:API 설치 방법

가장 권장하는 설치 순서:

1. **먼저 Termux:API 애플리케이션을 설치합니다.** (Termux 공식 권장으로는 F-Droid 앱 스토어에서 내려받거나 [Termux:API plugin releases](https://github.com/termux/termux-api/releases) 를 이용하세요).
2. **다음으로 Termux 본체 애플리케이션을 설치합니다.** (Termux 공식 권장으로는 F-Droid 앱 스토어에서 내려받거나 [Termux main app releases](https://github.com/termux/termux-app/releases) 를 이용하세요).
3. **Termux:API** 와 **Termux App** 을 그 순서대로 실행합니다.
4. Termux 터미널 안에서 `termux pkg` 로 `termux-api` 를 설치합니다:
```bash
pkg update
pkg install termux-api
```

**중요한 안내:**
1. **권한 관리**
   Termux 애플리케이션은 기능에 필요한 권한을 요청합니다. 필요에 따라 허용해 주세요.
2. **백그라운드 동작 요구 사항**
   - **Termux:API** 와 **Termux** 본체를 동시에 백그라운드로 계속 실행해 두어야 합니다.
   - **동작 방식 설명**:
     - Termux 본체(Client)는 `termux-api` 툴킷을 통해 Termux:API(Server) 와 통신합니다.
     - Termux:API 는 서버 역할을 맡아 시스템 레벨 기능 지원을 제공합니다.
   - **핵심 요건**: `termux-api` 기능을 쓸 때는 Termux:API 애플리케이션이 계속 살아 있어야 합니다.
> 📌 **팁**: 일부 Android 시스템은 백그라운드 서비스에 제한을 걸어 둘 수 있습니다.

## 결론: Termux 와 Android 기능을 더 효율적으로 호출하기

Termux 자체에도 Android 시스템 기능에 접근하는 인터페이스가 있지만, 사용법이 다소 흩어져 있습니다. `x-cmd` 가 제공하는 `m` 명령어 캡슐화를 통해 사용자는 음성, SMS, 배터리 상태, 진동 같은 기능을 복잡한 명령어를 외우지 않고 빠르게 호출할 수 있습니다.

이 도구는 자동화 스크립트, 시스템 모니터링, 데이터 알림 같은 시나리오에서 Termux 를 활용하고 싶은 개발자나 터미널 사용자에게 잘 맞습니다. 실용적인 사용성과 작업 효율을 크게 높여 줍니다.
