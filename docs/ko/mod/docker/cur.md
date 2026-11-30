---
url: /ko/mod/docker/cur.md
---
# x docker cur

현재 Docker 세션의 기본값 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | 모듈이 사용하는 현재 Docker 세션의 기본값을 설정 |


### x docker cur set

모듈이 사용하는 현재 Docker 세션의 기본값을 설정


- **사용법**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | 이미지 재구축 시 중국 미러 사용 (활성화 또는 비활성화) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | snap 기반 실행에 사용되는 기본 이미지 |


### x docker cur set refitcnmirror=

이미지 재구축 시 중국 미러 사용 (활성화 또는 비활성화)


- **사용법**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

snap 기반 실행에 사용되는 기본 이미지


- **사용법**:

```sh
x docker cur|--cur set snapdefault=
```