---
url: /ko/mod/eget/lsassetmap.md
---
# x eget lsassetmap

각 플랫폼의 최적 후보를 TSV 로 출력한다(독립 진단이며 다운로드 선택에는 영향을 주지 않는다)


::: tip `x eget lsasset`와 동일한 릴리스 JSON이지만 출력은 6행만( darwin/linux/win × arm64/amd64 )이며, 각 플랫폼에 대해 그 플랫폼에서 eget 이 고를 것을 보여준다. 빈 슬롯은 해당 플랫폼에서 임계 점수를 넘긴 에셋이 없다는 뜻이다.
`lsasset`와 차이: `lsasset` 는 모든 원본 에셋을 나열하지만 `lsassetmap` 은 플랫폼마다 최적 하나만 나열한다. `resolve` / `download` / `use` / `snap` 의 에셋 선택에는 영향이 없으며, 읽기 전용 진단이다.

사용 사례: 현재 플랫폼의 최적 점수가 의심스럽게 낮으면(겨우 5 를 넘음), 다른 플랫폼의 점수가 훨씬 높은지 확인한다. `--system` 지정 오류나 업스트림 누락을 시사한다.
:::


## 예시

6개 플랫폼에 걸친 ripgrep 의 최적 에셋을 본다

```sh
x eget lsassetmap BurntSushi/ripgrep
```

h5i 에 에셋이 없는 플랫폼을 찾아낸다

```sh
x eget lsassetmap h5i-dev/h5i
```

특정 태그에 대한 6개 플랫폼 맵

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## 사용법

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 릴리스 버전 태그를 지정한다 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--pre-release` | 프리릴리스 버전 허용 (--tag 를 지정하지 않은 경우에만) |
