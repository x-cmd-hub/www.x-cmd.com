---
url: /ko/mod/wkp/--cur.md
---
# x wkp --cur

현재 세션 기본값 관리


::: info
- endpoint: 엔드포인트 설정 (필수 아님)
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x wkp --cur set](#x-wkp-cur-set) | Wikipedia 설정 변경 |


### x wkp --cur set

Wikipedia 설정 변경


- **사용법**:

```sh
x wkp --cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x wkp --cur set proxy=](#x-wkp-cur-set-proxy) | 프록시 설정 |
| [x wkp --cur set endpoint=](#x-wkp-cur-set-endpoint) | API 엔드포인트 (필수 아님) |


### x wkp --cur set proxy=

프록시 설정


- **사용법**:

```sh
x wkp --cur set proxy=
```

### x wkp --cur set endpoint=

API 엔드포인트 (필수 아님)


- **사용법**:

```sh
x wkp --cur set endpoint=
```