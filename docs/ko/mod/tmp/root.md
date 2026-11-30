---
url: /ko/mod/tmp/root.md
---
# x tmp root

임시 루트 디렉터리 관리 (기본값 get)

## 사용법

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 하위 명령 (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | 경로 (set 하위 명령에서만 필요) |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | 현재 임시 루트 디렉터리 가져오기 |
| [x tmp root set](#x-tmp-root-set) | 임시 루트 디렉터리 설정 |


### x tmp root get

현재 임시 루트 디렉터리 가져오기


- **사용법**:

```sh
x tmp root get
```

### x tmp root set

임시 루트 디렉터리 설정


- **사용법**:

```sh
x tmp root set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 새 임시 루트 디렉터리 경로 |
