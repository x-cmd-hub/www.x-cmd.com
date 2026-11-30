---
url: /ko/mod/gh/package.md
---
# x gh package

GitHub packages 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | 소유자별 패키지 나열 |
| [x gh package info](#x-gh-package-info) | 패키지 정보 출력 |
| [x gh package rm](#x-gh-package-rm) | 패키지 삭제 |
| [x gh package tag](#x-gh-package-tag) | 패키지 태그 관리 |


### x gh package ls

소유자별 패키지 나열


- **예시**:

GitHub에서 Google 조직의 컨테이너 관련 패키지 나열

```sh
x gh package ls --owner google --package_type container
```

- **사용법**:

```sh
x gh package ls
```

### x gh package info

패키지 정보 출력


- **예시**:

slo-generator 패키지 정보 보기

```sh
x gh package info --owner google --package_type container slo-generator
```

- **사용법**:

```sh
x gh package info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |


### x gh package rm

패키지 삭제


- **예시**:

slo-generator 패키지 삭제

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **사용법**:

```sh
x gh package rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 이름 |


### x gh package tag

패키지 태그 관리


- **예시**:

slo-generator의 모든 태그 나열

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | 소유자별 패키지 태그 나열 |
| [x gh package tag info](#x-gh-package-tag-info) | 소유자의 패키지 태그 정보 가져오기 |
| [x gh package tag rm](#x-gh-package-tag-rm) | 소유자의 패키지 태그 삭제 |


### x gh package tag ls

소유자별 패키지 태그 나열


- **사용법**:

```sh
x gh package tag ls
```

### x gh package tag info

소유자의 패키지 태그 정보 가져오기


- **예시**:

slo-generator 패키지의 태그 가져오기(태그 ID 179480285)

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **사용법**:

```sh
x gh package tag info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 버전 ID(`x gh package tag ls`로 확인) |


### x gh package tag rm

소유자의 패키지 태그 삭제


- **예시**:

slo-generator 패키지의 태그 삭제(태그 ID 179480285)

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **사용법**:

```sh
x gh package tag rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 버전 ID(`x gh package tag ls`로 확인) |
