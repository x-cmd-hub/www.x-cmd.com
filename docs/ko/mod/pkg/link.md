---
url: /ko/mod/pkg/link.md
---
# x pkg link

shim 실행 파일을 이미 전역 PATH에 포함된 pkg 공용 bin 디렉터리에 심볼릭 링크하여 pkg 패키지를 전역에서 사용하도록 설정합니다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | 지정된 pkg 패키지를 전역 환경에 등록합니다 |
| [x pkg link rm](#x-pkg-link-rm) | 지정된 pkg 패키지를 전역 환경에서 등록 해제합니다 |
| [x pkg link exist](#x-pkg-link-exist) | 지정된 pkg 패키지가 전역 환경에 등록되어 있는지 확인합니다 |
| [x pkg link ls](#x-pkg-link-ls) | 전역 환경에 등록된 pkg 패키지를 나열합니다 |


### x pkg link add

지정된 pkg 패키지를 전역 환경에 등록합니다


- **사용법**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |
| `#2` | 패키지 버전, 지정하지 않으면 기본 버전이 사용됩니다 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sociality` |  | 지정된 pkg 패키지의 sociality를 설정합니다. [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


### x pkg link rm

지정된 pkg 패키지를 전역 환경에서 등록 해제합니다


- **사용법**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |
| `#2` | 패키지 버전, 지정하지 않으면 기본 버전이 사용됩니다 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


### x pkg link exist

지정된 pkg 패키지가 전역 환경에 등록되어 있는지 확인합니다


- **사용법**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |
| `#2` | 패키지 버전, 지정하지 않으면 기본 버전이 사용됩니다 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


### x pkg link ls

전역 환경에 등록된 pkg 패키지를 나열합니다


- **사용법**:

```sh
x pkg link ls [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |
