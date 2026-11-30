---
url: /ko/mod/pkg/path.md
---
# x pkg path

지정된 패키지의 bin 디렉터리를 현재 환경의 PATH에 추가하여 pkg 패키지를 활성화합니다(현재 셸 세션에서만 유효)

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | 지정된 pkg 패키지를 현재 환경에 등록합니다 |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | 지정된 pkg 패키지를 현재 환경에서 등록 해제합니다 |
| [x pkg path add](#x-pkg-path-add) | 지정된 pkg 패키지를 현재 환경에 등록합니다 |
| [x pkg path rm](#x-pkg-path-rm) | 지정된 pkg 패키지를 현재 환경에서 등록 해제합니다 |


### x pkg path --activate

지정된 pkg 패키지를 현재 환경에 등록합니다


- **사용법**:

```sh
x pkg path --activate [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


### x pkg path --deactivate

지정된 pkg 패키지를 현재 환경에서 등록 해제합니다


- **사용법**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 식별자, 기본값 X |
| `--sphereroot` |  | sphere 루트 경로, 기본값 $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | 패키지가 일치하는 시스템 및 CPU 아키텍처, 형식은 &lt;os&gt;/&lt;arch&gt; (예: linux/x64). 지정하지 않으면 현재 환경의 시스템 및 CPU 아키텍처가 사용된다. |


### x pkg path add

지정된 pkg 패키지를 현재 환경에 등록합니다


- **사용법**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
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


### x pkg path rm

지정된 pkg 패키지를 현재 환경에서 등록 해제합니다


- **사용법**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
