---
url: /ko/mod/epoch.md
---
# x epoch

Unix epoch 타임스탬프 조회, 계산, 검증; 초 / 밀리초 / 차이 / 범위 / 파일 저장소 지원


::: tip
스크립트 소요 시간 측정: 시작할 때 `start=$(x epoch ms)`, 끝날 때 `x epoch minus "$start"`; -H 를 추가하면 1h30m 형식이 됩니다
:::

::: tip
토큰이나 캐시가 곧 만료되나요? 일반 타임스탬프는 `x epoch now --le 5m <ts>`, 저장소 파일은 `x epoch store is --le 5m <key>`
:::

::: tip
여러 스크립트가 캐시/락 파일을 공유하나요? 저장소를 사용하세요. 기본값은 $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt; 이며, 디렉터리는 --store 로 변경합니다
:::

::: tip
접미사 `_` 가 붙은 서브커맨드(get_/ms_/real_/real3_/now_/minus_/read_)는 무출력 변형입니다. 출력하는 대신 x_ 를 설정하므로 스크립트에서 이어서 처리할 수 있습니다
:::


## 예시

예제: 현재 초 단위 타임스탬프

```sh
x epoch get
```

예제: 밀리초 소수점을 포함한 현재 타임스탬프

```sh
x epoch real
```

예제: 해당 타임스탬프부터 현재까지의 초 수

```sh
x epoch minus 1710000000
```

예제: 빌드 산출물에 현재 epoch 타임스탬프 찍기

```sh
x epoch store write build-artifacts
```

시나리오: 토큰 경과 시간이 10분~1시간인지 검증 (곧 만료되는지 확인)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

시나리오: 사용자 캐시 디렉터리의 타임스탬프가 최근 5분 이내인지 확인

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

시나리오: 패키지 메타데이터에 타임스탬프 찍기 + 7일 TTL 검사 (전체 흐름)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

시나리오: 사용자 캐시 디렉터리 타임스탬프 + 1일 TTL 검사

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x epoch get](/ko/mod/epoch/get.md) | 현재 Unix 타임스탬프 조회 (정수 초) |
| [x epoch ms](/ko/mod/epoch/ms.md) | 현재 Unix 타임스탬프 조회 (정수 밀리초, 예: 1710000000123) |
| [x epoch real](/ko/mod/epoch/real.md) | 현재 Unix 타임스탬프 조회 (밀리초 소수점 포함 초 단위, 예: 1710000000.123) |
| [x epoch day](/ko/mod/epoch/day.md) | 현재 정수 일 번호 (epoch/86400, 같은 날 안에서는 고정) |
| [x epoch river](/ko/mod/epoch/river.md) | 시간의 강 위의 몇 가지 좌표 |
| [x epoch minus](/ko/mod/epoch/minus.md) | 타임스탬프 차이 계산 (읽기 쉬운 출력은 선택 사항) |
| [x epoch now](/ko/mod/epoch/now.md) | 타임스탬프가 현재로부터 일정 기간 내에 있는지 확인 (--le 및/또는 --ge 지정 필요) |
| [x epoch store](/ko/mod/epoch/store.md) | 저장소 기반 epoch 파일 작업 (write, read, is, rm). --store/--fp 로 경로를 재지정할 수 있습니다 |
