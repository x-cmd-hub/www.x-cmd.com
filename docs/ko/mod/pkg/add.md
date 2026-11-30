---
url: /ko/mod/pkg/add.md
---
# x pkg add

지정된 패키지를 설치하고 배포합니다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | 지정된 컴파일 및 패키징된 패키지를 다운로드하고 마이그레이션합니다 |


### x pkg add --prebuild

지정된 컴파일 및 패키징된 패키지를 다운로드하고 마이그레이션합니다


- **사용법**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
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
