---
url: /ko/mod/cve/repo.md
---
# x cve repo

CVEProject/cvelistV5 전체 로컬 복제본 관리(레거시)

## 예시

CVEProject/cvelistV5 를 로컬 캐시로 클론 또는 풀하기

```sh
x cve repo update
```

로컬 cvelistV5 클론으로 이동하기 (없으면 생성함)

```sh
x cve repo cd
```

로컬 클론에서 단일 CVE ID의 원본 JSON 출력

```sh
x cve repo info CVE-2024-0001
```

로컬 클론 아래의 모든 CVE JSON 파일 경로 출력

```sh
x cve repo all
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | 로컬 캐시에 CVEProject/cvelistV5 가 없으면 클론하고, 있으면 pull 수행 |
| [x cve repo cd](#x-cve-repo-cd) | 로컬 클론이 존재하는지 확인한 뒤 그 안으로 이동하기 |
| [x cve repo info](#x-cve-repo-info) | 로컬 클론에서 단일 CVE ID의 원본 JSON 출력 |
| [x cve repo all](#x-cve-repo-all) | 로컬 클론 아래의 모든 CVE JSON 파일 경로 나열 |


### x cve repo update

로컬 캐시에 CVEProject/cvelistV5 가 없으면 클론하고, 있으면 pull 수행


- **사용법**:

```sh
x cve repo update
```

### x cve repo cd

로컬 클론이 존재하는지 확인한 뒤 그 안으로 이동하기


- **사용법**:

```sh
x cve repo cd
```

### x cve repo info

로컬 클론에서 단일 CVE ID의 원본 JSON 출력


- **사용법**:

```sh
x cve repo info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | CVE id, 예를 들어 CVE-2024-0001 |


### x cve repo all

로컬 클론 아래의 모든 CVE JSON 파일 경로 나열


- **사용법**:

```sh
x cve repo all
```