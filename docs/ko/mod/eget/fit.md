---
url: /ko/mod/eget/fit.md
---
# x eget fit

슬롯별 최적 에셋 라우팅 (platform/* + runtime/*)


::: tip 슬롯당 한 행: `platform/<os>/<arch>`(6개 슬롯: darwin/linux/win × arm64/x64),
그리고 `runtime/<type>`(플랫폼 무관: pex whl jar pyz js sh py crate wasm),

그리고 `runtime/<type>/<x64|arm64>`(OS 종속: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node).

빈 슬롯은 버려진다(프로젝트가 제공하지 않는 슬롯에는 행이 없다). 각 런타임 슬롯은 가장 작은 에셋을 고른다.

점수: platform/* 는 BISCORING(0-100+, 임계값=5)을 사용하고 runtime/* 는 0 으로 고정이다.

`x eget assetfit` 의 반대다: assetfit 은 에셋 단위(에셋당 하나의 라벨)이고 fit 은 슬롯 단위(슬롯당 하나의 에셋)다.

읽기 전용 진단이며 `download` / `use` / `snap` / `resolve` 에 영향을 주지 않는다.
:::


## 예시

6개 플랫폼 + 런타임 슬롯 전반에서 ripgrep 의 최적 에셋

```sh
x eget fit BurntSushi/ripgrep
```

h5i 에 없는 플랫폼 (빈 슬롯은 버려짐)

```sh
x eget fit h5i-dev/h5i
```

yml 출력 (eget/collectedAt 아래에 중첩되어 통계 도구용)

```sh
x eget fit --yml BurntSushi/ripgrep
```

## 사용법

```sh
x eget fit [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-t`, `--tag` | 릴리스 버전 태그 지정 |
| `--pre-release` | 프리릴리스 버전 허용 (--tag 를 지정하지 않은 경우에만) |
