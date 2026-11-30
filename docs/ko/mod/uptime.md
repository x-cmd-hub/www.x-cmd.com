---
url: /ko/mod/uptime.md
---
# x uptime

구조화된 YAML 출력을 지원하는 강화된 `uptime` 명령.

시스템 가동 시간, 로그인한 사용자 수, 로드 평균(1/5/15분)을 표시합니다.

네이티브 uptime, busybox, Windows용 cosmo 백엔드를 지원합니다.



로드 평균은 시스템의 혼잡도, 즉 CPU나 I/O를 기다리는 프로세스 수를

나타냅니다. 세 값은 단기(1분), 중기(5분), 장기(15분) 추세를 보여줍니다.


::: tip Windows에는 네이티브 uptime이 없습니다. x uptime은 자동으로 cosmo 바이너리를 사용합니다.
cosmo에 대한 자세한 정보는 `x cosmo -h`를 참조하세요.
:::


## 예시

가동 시간과 로드를 YAML 형식으로 표시 (기본값)

```sh
x uptime
```

uptime 명령의 원시 출력 표시

```sh
x uptime --raw
```

가동 시간을 초 단위로 표시

```sh
x uptime get
```

부팅 이후 누적 유휴 시간을 초 단위로 표시 (모든 코어 합계)

```sh
x uptime idle
```

가동 시간, 코어 수, 유휴율 표시

```sh
x uptime summary
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x uptime get](/ko/mod/uptime/get.md) | 시스템 가동 시간을 초 단위로 표시 |
| [x uptime get_](/ko/mod/uptime/get_.md) | 내부 인터페이스, 변수 x_ 로 가동 시간을 초 단위로 반환 |
| [x uptime idle](/ko/mod/uptime/idle.md) | 부팅 이후 누적 유휴 시간을 초 단위로 표시 (모든 코어 합계) |
| [x uptime idle_](/ko/mod/uptime/idle_.md) | 내부 인터페이스, 변수 x_ 로 유휴 시간을 초 단위로 반환 |
| [x uptime summary](/ko/mod/uptime/summary.md) | 시스템 가동 시간, CPU 코어 수, 유휴율 표시 |
