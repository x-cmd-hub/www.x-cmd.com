---
url: /ko/mod/coincap/--cfg.md
---
# x coincap --cfg

apikey 등 설정 항목을 관리합니다


::: info
- apikey: CoinCap API 키 설정
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | 설정 항목을 출력합니다 |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | 프록시 설정 |
| [x coincap --cfg set](#x-coincap-cfg-set) | CoinCap 설정하기 |


### x coincap --cfg cat

설정 항목을 출력합니다


- **사용법**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

apikey


- **사용법**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

프록시 설정


- **사용법**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

CoinCap 설정하기


- **사용법**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | 프록시 설정 |


### x coincap --cfg set apikey=

apikey


- **사용법**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

프록시 설정


- **사용법**:

```sh
x coincap --cfg set proxy=
```