---
url: /ko/mod/cpu.md
---
# x cpu

CPU 도구는 세 가지 모드를 제공합니다:
- "x cpu"(기본값 = sum): 정적 정보 + 실시간 부하를 한 화면에서 확인
- "x cpu info": 정적 하드웨어 정보만 표시(모델, 캐시, ARM 기능 등)
- "x cpu stat": 실시간 CPU 부하만 표시(전체 + 코어별 사용률)

또한 바이트 순서 감지를 지원합니다. 출력이 통합된 크로스 플랫폼 도구입니다.


::: tip
Apple Silicon Mac(예: M1/M2/M3)에서는 처음 2개 코어(cpu0, cpu1)가 효율 코어(E-core)이고 나머지 8개는 성능 코어(P-core)입니다. `x cpu` 또는 `x cpu stat` 을 실행하면 코어별 실시간 부하와 종류를 볼 수 있습니다.
:::


## 예시

예: 전체 CPU 개요 표시 (info + stat)

```sh
x cpu
```

예: CPU 정적 하드웨어 정보만 표시

```sh
x cpu info
```

예: 기본 CPU 정보 표시

```sh
x cpu info --simple
```

예: 실시간 CPU 부하만 표시

```sh
x cpu stat
```

예: 시스템 바이트 순서 감지

```sh
x cpu endianness
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cpu sum](/ko/mod/cpu/sum.md) | 먼저 모든 정적 하드웨어 필드를 표시한 뒤 실시간 CPU 부하 통계를 덧붙입니다 (`x cpu` 를 단독 실행한 것과 동일) |
| [x cpu info](/ko/mod/cpu/info.md) | CPU 정적 하드웨어 정보만 표시합니다(부하 통계 제외). |
| [x cpu stat](/ko/mod/cpu/stat.md) | 실시간 CPU 부하 통계만 표시합니다(하드웨어 정보 제외). |
| [x cpu endianness](/ko/mod/cpu/endianness.md) | 시스템 바이트 순서 감지 (l = 리틀 엔디안, b = 빅 엔디안) |
