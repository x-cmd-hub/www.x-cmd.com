---
url: /ko/mod/gpu.md
---
# x gpu

세 가지 모드(sum/info/stat)를 제공하는 GPU 도구이며, 통합 출력 형식으로 크로스 플랫폼 지원


::: tip
전체 스냅숏이 필요하신가요? `x gpu`는 info(하드웨어 기능)와 stat(실시간 부하)를 합쳐 보여줍니다
:::

::: tip
스크립트에서 통계를 수집하시나요? `x gpu stat`는 실시간 사용률/메모리만 출력하므로 파이프 처리에 적합합니다
:::

::: tip
Metal 지원 기능, 디스플레이, 주사율이 필요하신가요? `x gpu info`에는 사용률이 포함되지 않습니다
:::

::: tip
macOS에서는 info가 기본적으로 1일 캐시됩니다. `--fresh`를 추가하면 system_profiler/ioreg를 다시 실행합니다
:::

::: tip
기본 정보만 필요하신가요? `x gpu info --simple`은 Metal API와 IOKit 추가 필드를 건너뜁니다
:::


## 예시

예시: 전체 GPU 개요 표시 (info + stat)

```sh
x gpu
```

예시: GPU 정적 하드웨어 정보만 표시

```sh
x gpu info
```

예시: 기본 GPU 정보 표시

```sh
x gpu info --simple
```

예시: 캐시를 강제로 갱신하고 GPU 정보를 다시 가져오기

```sh
x gpu info --fresh
```

예시: 실시간 GPU 사용률만 표시

```sh
x gpu stat
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gpu sum](/ko/mod/gpu/sum.md) | "x gpu info"와 "x gpu stat"를 하나의 출력으로 합칩니다 ("x gpu"를 직접 실행하는 것과 같습니다) |
| [x gpu info](/ko/mod/gpu/info.md) | GPU 정적 하드웨어 정보만 표시합니다 (사용률 통계는 제외) |
| [x gpu stat](/ko/mod/gpu/stat.md) | 실시간 GPU 사용률과 메모리 사용량만 표시합니다 (하드웨어 정보는 제외) |
