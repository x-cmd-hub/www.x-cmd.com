---
url: /ko/mod/gddy/domain.md
---
# x gddy domain

도메인 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | 도메인을 조회할 Shopper ID |
| [x gddy domain available](#x-gddy-domain-available) | 지정된 도메인을 사용할 수 있는지 확인 (이 API를 사용하려면 계정에 도메인이 최소 20개 필요) |
| [x gddy domain info](#x-gddy-domain-info) | 지정된 도메인의 세부 정보를 조회 |
| [x gddy domain record](#x-gddy-domain-record) | 레코드 관리 |


### x gddy domain ls

도메인을 조회할 Shopper ID


- **사용법**:

```sh
x gddy domain ls
```

### x gddy domain available

지정된 도메인을 사용할 수 있는지 확인 (이 API를 사용하려면 계정에 도메인이 최소 20개 필요)


- **사용법**:

```sh
x gddy domain available <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용 가능 여부를 확인할 도메인 이름 |


### x gddy domain info

지정된 도메인의 세부 정보를 조회


- **사용법**:

```sh
x gddy domain info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 세부 정보를 조회할 도메인 이름 |


### x gddy domain record

레코드 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | 지정된 DNS 레코드를 지정된 도메인에 추가 |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | 대화형 UI로 지정된 도메인의 DNS 레코드 조회 |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | 터미널 테이블로 지정된 도메인의 DNS 레코드 조회 |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | 지정된 유형과 이름으로 지정된 도메인 편집 |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | 지정된 유형과 이름으로 지정된 도메인의 모든 DNS 레코드 삭제 |


### x gddy domain record add

지정된 DNS 레코드를 지정된 도메인에 추가


- **사용법**:

```sh
x gddy domain record add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | DNS 레코드를 추가할 도메인 |


### x gddy domain record ls

대화형 UI로 지정된 도메인의 DNS 레코드 조회


- **사용법**:

```sh
x gddy domain record ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | DNS 레코드를 조회할 도메인 |


### x gddy domain record ll

터미널 테이블로 지정된 도메인의 DNS 레코드 조회


- **사용법**:

```sh
x gddy domain record ll <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | DNS 레코드를 조회할 도메인 |


### x gddy domain record edit

지정된 유형과 이름으로 지정된 도메인 편집


- **사용법**:

```sh
x gddy domain record edit <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | DNS 레코드를 편집할 도메인 |


### x gddy domain record rm

지정된 유형과 이름으로 지정된 도메인의 모든 DNS 레코드 삭제


- **사용법**:

```sh
x gddy domain record rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | DNS 레코드를 삭제할 도메인 |
