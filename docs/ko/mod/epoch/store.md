---
url: /ko/mod/epoch/store.md
---
# x epoch store

저장소 기반 epoch 파일 작업 (write, read, is, rm). --store/--fp 로 경로를 재지정할 수 있습니다


::: info
경로 결정: --fp &lt;path&gt; 는 모든 것을 재지정합니다. 그 외에는 &lt;--store&gt;/&lt;key&gt; 이며 기본값은 --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
저장소 파일의 신선도를 빠르게 확인하려면? `x epoch store --le 5m <key>` 만 실행하면 됩니다. 서브커맨드를 생략하면 기본이 is 입니다
:::

::: tip
메타데이터 줄(예: key=v version=2)을 기록했나요? `read` 는 1번째 줄(epoch)만 가져오고, 나머지는 `cat` / `tail -n +2` / `awk` 를 사용하세요
:::

::: tip
밀리초 정밀도가 필요하신가요? write 에 --real 을 추가하면 파일이 1710000000.123 이 되고, is 가 소수점을 감지해 자동으로 밀리초 정밀도를 사용합니다
:::


## 예시

예제: 빌드 산출물에 현재 epoch 타임스탬프 찍기

```sh
x epoch store write build-artifacts
```

예제: 최근 1시간 이내에 기록된 빌드 산출물은 신선한 것으로 간주

```sh
x epoch store is --le 1h build-artifacts
```

예제: 빌드 타임스탬프 읽기 (스크립트에서 비교 가능)

```sh
x epoch store read build-artifacts
```

예제: 빌드 스탬프 정리 (없어도 오류 없음)

```sh
x epoch store rm build-artifacts
```

시나리오: 패키지 메타데이터에 타임스탬프 찍기 + 7일 TTL 검사 (전체 흐름)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

시나리오: 기록 후 전체 파일 확인 (메타데이터 줄 포함)

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

시나리오: 사용자 캐시 디렉터리 타임스탬프 + 1일 TTL 검사

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | 현재 epoch 을 &lt;store&gt;/&lt;key&gt; 에 기록 (첫 줄은 epoch, 이후 줄은 메타데이터) |
| [x epoch store read](#x-epoch-store-read) | &lt;store&gt;/&lt;key&gt; 를 읽어 출력 (첫 번째 줄인 epoch 만) |
| [x epoch store is](#x-epoch-store-is) | &lt;store&gt;/&lt;key&gt; 가 현재로부터 일정 기간 내에 있는지 확인 (--le 및/또는 --ge 지정 필요) |
| [x epoch store exist](#x-epoch-store-exist) | &lt;store&gt;/&lt;key&gt; 가 존재하는지 확인 (저장소 경로 해결을 통해; 종료 코드 0/1, 출력 없음) |
| [x epoch store rm](#x-epoch-store-rm) | &lt;store&gt;/&lt;key&gt; 삭제 (파일이 없어도 오류 없음) |
| [x epoch store which](#x-epoch-store-which) | &lt;store&gt;/&lt;key&gt; 의 해석된 경로를 출력 (파일 I/O 없음, 경로 해석만 수행) |


### x epoch store write

현재 epoch 을 &lt;store&gt;/&lt;key&gt; 에 기록 (첫 줄은 epoch, 이후 줄은 메타데이터)


- **예시**:

예제: 빌드 산출물에 현재 epoch 타임스탬프 찍기

```sh
x epoch store write build-artifacts
```

예제: real 형식으로 기록 (is 가 밀리초 정밀도를 자동 감지)

```sh
x epoch store write --real build-artifacts
```

예제: epoch 을 기록한 뒤 메타데이터 줄 추가; 사용자 캐시 디렉터리에는 --fp 사용

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **사용법**:

```sh
x epoch store write [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--real` | 소수점 있는 초(예: 1710000000.123)를 기록합니다. is 는 자동으로 밀리초 정밀도를 사용합니다 |
| `--store` &lt;dir&gt; | 저장소 디렉터리 재지정 (기본값 $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | 명시적인 전체 파일 경로 사용 (--store + &lt;key&gt; 보다 우선) |


### x epoch store read

&lt;store&gt;/&lt;key&gt; 를 읽어 출력 (첫 번째 줄인 epoch 만)


- **예시**:

예제: 빌드 산출물의 타임스탬프 읽기

```sh
x epoch store read build-artifacts
```

예제: 사용자 캐시 디렉터리의 명시적 경로에는 --fp 사용

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **사용법**:

```sh
x epoch store read [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 저장소 디렉터리 재지정 |
| `--fp` &lt;path&gt; | 명시적인 전체 파일 경로 사용 |


### x epoch store is

&lt;store&gt;/&lt;key&gt; 가 현재로부터 일정 기간 내에 있는지 확인 (--le 및/또는 --ge 지정 필요)


- **예시**:

예제: 최근 1시간 이내에 기록된 빌드 산출물은 신선한 것으로 간주

```sh
x epoch store is --le 1h build-artifacts
```

예제: 패키지 메타데이터 경과 시간이 1분~5분

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

예제: --fp 로 사용자 캐시 디렉터리의 1일 TTL 검사

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

예제: 캐시가 존재하지만 1시간을 넘었습니다 — 재생성 필요

```sh
x epoch store is --ge 1h build-artifacts
```

- **사용법**:

```sh
x epoch store is [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | 상한: 현재로부터 이 기간 내에 있어야 함 (--ge 를 지정하지 않으면 필수). --in 은 같은 뜻 |
| `--ge` &lt;duration&gt; | 하한: 최소한 이 기간만큼 경과했어야 함 (예: 1h = 최소 1시간 전) |
| `--store` &lt;dir&gt; | 저장소 디렉터리 재지정 |
| `--fp` &lt;path&gt; | 명시적인 전체 파일 경로 사용 (--store + &lt;key&gt; 보다 우선) |


### x epoch store exist

&lt;store&gt;/&lt;key&gt; 가 존재하는지 확인 (저장소 경로 해결을 통해; 종료 코드 0/1, 출력 없음)


- **예시**:

예제: 캐시 파일이 있을 때만 계속 진행

```sh
x epoch store exist build-artifacts
```

예제: 캐시가 있고 1시간을 넘었습니다 — 재생성 필요

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **사용법**:

```sh
x epoch store exist [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 저장소 디렉터리 재지정 |
| `--fp` &lt;path&gt; | 명시적인 전체 파일 경로 사용 |


### x epoch store rm

&lt;store&gt;/&lt;key&gt; 삭제 (파일이 없어도 오류 없음)


- **예시**:

예제: 빌드 스탬프 정리 (없어도 오류 없음)

```sh
x epoch store rm build-artifacts
```

예제: 사용자 캐시 디렉터리의 명시적 경로 삭제에는 --fp 사용

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **사용법**:

```sh
x epoch store rm [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 저장소 디렉터리 재지정 |
| `--fp` &lt;path&gt; | 명시적인 전체 파일 경로 사용 |


### x epoch store which

&lt;store&gt;/&lt;key&gt; 의 해석된 경로를 출력 (파일 I/O 없음, 경로 해석만 수행)


- **예시**:

예제: &lt;store&gt;/build-artifacts 의 전체 경로 출력

```sh
x epoch store which build-artifacts
```

예제: --store 를 사용하면 사용자 지정 디렉터리에서 해석된 경로를 볼 수 있습니다

```sh
x epoch store which --store /tmp/alt build-artifacts
```

예제: --fp 는 사용자 캐시 디렉터리의 명시적 경로만 그대로 출력

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **사용법**:

```sh
x epoch store which [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 저장소 디렉터리 재지정 |
| `--fp` &lt;path&gt; | 명시적인 전체 파일 경로 사용 |
