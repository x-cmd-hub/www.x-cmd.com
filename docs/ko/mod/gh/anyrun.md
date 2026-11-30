---
url: /ko/mod/gh/anyrun.md
---
# x gh anyrun

GitHub Actions를 통한 서버리스 스크립트 실행기


::: info 첫 단계(저장소당 한 번): `x gh anyrun init -r <owner/repo>`
워크플로를 저장소에 업로드합니다. 첫 `run` 전에 반드시 실행해야 합니다.
:::

::: info 로컬 스크립트는 확장자에 따라 실행됩니다: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
인라인 명령어 앞에는 `--`를 사용하세요. `run`은 대기 후 `output.log`를 출력합니다. `wait`는 Run ID가 있을 때만 사용하세요.

workflow 템플릿을 업데이트한 후에는 `init`을 다시 실행하세요.
:::

::: tip 일회성 작업, 외부 네트워크 점검, 로컬에서 실행하고 싶지 않은 스크립트에 유용합니다.
러너는 bash, python3, bun이 포함된 ubuntu-latest입니다. 그 외 도구는 스크립트 안에서 설치하세요.
:::


## 예시

예: 저장소에 대해 워크플로를 한 번 설정

```sh
x gh anyrun init -r <owner/repo>
```

예: 인라인 셸 명령을 실행하고 출력 표시

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

예: 깨끗한 Ubuntu 러너에서 파이프라인 실행

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

예: 로컬 셸 스크립트를 업로드하고 실행

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

예: python3 로 로컬 Python 스크립트 실행

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

예: bun 으로 로컬 TypeScript 파일 실행

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

시나리오: dev 브랜치의 워크플로를 사용하여 실행

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

시나리오: 분리된 실행을 기다리고 출력 표시

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | 저장소에서 anyrun 워크플로 초기화 |
| [x gh anyrun run](#x-gh-anyrun-run) | GitHub Actions에서 스크립트 실행 |
| [x gh anyrun wait](#x-gh-anyrun-wait) | 워크플로 실행이 완료될 때까지 대기 |


### x gh anyrun init

저장소에서 anyrun 워크플로 초기화



::: info `.github/workflows/x-cmd-gh-anyrun.yml`을 대상 저장소에 업로드합니다.
각 저장소마다 한 번만 필요하며, x-cmd에서 워크플로 템플릿을 업데이트한 뒤에는 `init`을 다시 실행하세요.
:::


- **예시**:

예시: 저장소를 한 번만 설정하기

```sh
x gh anyrun init -r <owner/repo>
```

예시: 워크플로를 특정 브랜치에 업로드하기

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

시나리오: anyrun 워크플로 템플릿을 업데이트한 뒤 다시 업로드

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **사용법**:

```sh
x gh anyrun init
```

### x gh anyrun run

GitHub Actions에서 스크립트 실행



::: info 첫 단계(저장소당 한 번): `x gh anyrun init -r <owner/repo>`
해당 저장소에서 첫 `run` 전에 반드시 필요합니다.
:::

::: info 로컬 스크립트는 확장자에 따라 실행됩니다: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
인라인 명령어 앞에는 `--`를 사용하세요. `run`은 대기한 뒤 `output.log`를 출력합니다.
:::

::: tip 인라인 명령어는 runner에서 `inline-command.sh`로 저장된 뒤 bash로 실행됩니다.
자동 대기가 실패하면 출력된 Run ID를 메모하고 `x gh anyrun wait -r <owner/repo> <run_id>`를 사용하세요.
:::

::: tip
runner는 ubuntu-latest이며 bash, python3, bun이 포함됩니다. 그 외 도구는 스크립트 안에서 설치하세요.
:::


- **예시**:

예시: 인라인 셸 명령어 실행

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

예시: 따옴표로 묶인 공백이 있는 인라인 명령어(끝까지 그대로 유지됨)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

예시: 깨끗한 Ubuntu runner에서 파이프라인 실행

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

예시: 로컬 셸 스크립트를 업로드하고 실행

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

예시: 로컬 Python 스크립트를 python3로 실행

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

예시: 로컬 TypeScript 파일을 bun으로 실행

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

예시: 로컬 ESM JavaScript 파일을 bun으로 실행

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

시나리오: dev 브랜치의 워크플로 사용(해당 브랜치에서 init한 후)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **사용법**:

```sh
x gh anyrun run <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 인라인 명령어 또는 로컬 스크립트 경로. 옵션과 명령어를 구분하려면 `--`를 사용하세요 |


### x gh anyrun wait

워크플로 실행이 완료될 때까지 대기



::: info 실행 상태를 10초마다 폴링하여 완료될 때까지 기다린 뒤 `x-cmd-gh-anyrun-output`을 다운로드하고
`output.log`를 출력합니다. `run`은 이미 자동으로 기다리므로, 분리 실행에는 `wait`를 사용하세요.
:::


- **예시**:

예시: 실행을 기다리고 출력 표시

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

시나리오: anyrun 실행 목록에서 Run ID 찾기

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **사용법**:

```sh
x gh anyrun wait <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 실행 ID (`x gh anyrun run`이 출력하며, `x gh action run ll`로도 구할 수 있음) |
