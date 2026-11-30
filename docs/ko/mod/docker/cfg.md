---
url: /ko/mod/docker/cfg.md
---
# x docker cfg

Docker 모듈 관련 설정 파일 및 환경설정 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | 세션의 모든 기본값을 지우고 설정 파일의 기본값으로 되돌립니다 |
| [x docker cfg cat](#x-docker-cfg-cat) | 현재 세션의 모든 기본값 표시 |
| [x docker cfg set](#x-docker-cfg-set) | 모듈이 사용하는 현재 Docker 세션의 기본값을 설정 |


### x docker cfg clear

세션의 모든 기본값을 지우고 설정 파일의 기본값으로 되돌립니다


- **사용법**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

현재 세션의 모든 기본값 표시


- **사용법**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

모듈이 사용하는 현재 Docker 세션의 기본값을 설정


- **사용법**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | 이미지 재구축 시 중국 미러 사용 (활성화 또는 비활성화) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | snap 기반 실행에 사용되는 기본 이미지 |


### x docker cfg set refitcnmirror=

이미지 재구축 시 중국 미러 사용 (활성화 또는 비활성화)


- **사용법**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

snap 기반 실행에 사용되는 기본 이미지


- **사용법**:

```sh
x docker cfg|--cfg set snapdefault=
```