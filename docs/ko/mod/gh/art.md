---
url: /ko/mod/gh/art.md
---
# x gh art

`x gh action artifact` 의 축약 별칭

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | 소유자를 지정해 아티팩트를 대화형으로 표시 |
| [x gh art ll](#x-gh-art-ll) | 저장소의 아티팩트 목록 보기 |
| [x gh art info](#x-gh-art-info) | 워크플로 실행의 아티팩트 상세 정보 가져오기 |
| [x gh art rm](#x-gh-art-rm) | 저장소의 아티팩트 제거 |
| [x gh art download](#x-gh-art-download) | 저장소 아티팩트에서 artifact 다운로드 |


### x gh art ls

소유자를 지정해 아티팩트를 대화형으로 표시


- **예시**:

워크플로 정보를 표시하는 대화형 테이블

```sh
x gh action artifact ls -r x-cmd/xx
```

- **사용법**:

```sh
x gh art ls
```

### x gh art ll

저장소의 아티팩트 목록 보기


- **예시**:

워크플로 정보를 표시하는 터미널 테이블

```sh
x gh action artifact ll -r x-cmd/xx
```

- **사용법**:

```sh
x gh art ll
```

### x gh art info

워크플로 실행의 아티팩트 상세 정보 가져오기


- **예시**:

x-cmd/xx 저장소에서 워크플로 ID 1587823767 의 빌드 아티팩트 세부 정보를 가져오기

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **사용법**:

```sh
x gh art info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 아티팩트 ID (`x gh action artifact ls` 로 획득) |


### x gh art rm

저장소의 아티팩트 제거


- **예시**:

x-cmd/xx 저장소에서 워크플로 ID 1587823767 의 빌드 아티팩트를 삭제

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **사용법**:

```sh
x gh art rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 아티팩트 ID (`x gh action artifact ls` 로 획득) |


### x gh art download

저장소 아티팩트에서 artifact 다운로드


- **예시**:

x-cmd/xx 저장소에서 워크플로 실행 1587823767 의 빌드 아티팩트를 다운로드

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

`x-cmd/xx` 저장소에서 워크플로 ID 1587823767 의 빌드 아티팩트를 현재 디렉터리에 다운로드

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **사용법**:

```sh
x gh art download|install <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 아티팩트 ID (`x gh action artifact ls` 로 획득) |
