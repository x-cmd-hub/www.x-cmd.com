---
url: /ko/mod/osv/vuln.md
---
# x osv vuln

지정된 취약점 ID의 정보를 가져오기

## 예시

OSV-2020-111의 취약점 정보를 가져옵니다.

```sh
x osv vuln OSV-2020-111
```

OSV-2020-111의 취약점 정보를 가져와 JSON 형식으로 출력합니다.

```sh
x osv vuln --json OSV-2020-111
```

## 사용법

```sh
x osv vuln [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 취약점 ID |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yml` | YAML 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
