---
url: /ko/mod/ip/cidr.md
---
# x ip cidr

CIDR 관련 정보 표시

## 예시

네트워크 192.168.1.0/24의 클래스 및 CIDR 정보를 표시합니다

```sh
x ip cidr 192.168.1.0/24
```

네트워크 192.168.1.0/24의 클래스 및 CIDR 정보를 표시합니다

```sh
x ip 192.168.1.0/24
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | RFC 3330에 정의된 주소 블록 사용법 설명 |
| [x ip cidr info](#x-ip-cidr-info) | IP 주소의 분류 속성, 서브넷 주소 및 해당 서브넷 내의 IP 수를 표시합니다 |


### x ip cidr ls

RFC 3330에 정의된 주소 블록 사용법 설명


- **예시**:

RFC 3330에 정의된 주소 블록과 그 용도가 대화형 테이블 앱에 표시되었습니다.

```sh
x ip cidr ls
```

RFC 3330에 정의된 주소 블록과 그 용도를 파이프로 전달하고(TSV 형식으로 자동 출력) awk로 1번과 3번 열을 출력합니다

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

RFC 3330에 정의된 주소 블록과 그 용도가 CSV 형식으로 표시되었습니다.

```sh
x ip cidr ls --csv
```

- **사용법**:

```sh
x ip cidr ls
```

### x ip cidr info

IP 주소의 분류 속성, 서브넷 주소 및 해당 서브넷 내의 IP 수를 표시합니다


- **사용법**:

```sh
x ip cidr info
```