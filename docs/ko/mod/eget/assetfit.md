---
url: /ko/mod/eget/assetfit.md
---
# x eget assetfit

에셋별 보기 — 각 에셋에 fit 라벨을 부여한다


::: tip 에셋마다 한 행, 단일 fit 라벨로 표시한다(`+`로 연결한 다중 라벨이 아니다).
세 가지 라벨 형태:
  - `platform/<os>/<arch>` — 단일 플랫폼(예: `platform/darwin/arm64`)
  - `platform/<os>/universal` — 진짜 fat/universal 바이너리(이름에 `universal` 토큰이 있거나 두 아키텍처 토큰이 모두 있음)
  - `runtime/<type>` 또는 `runtime/<type>/<arch>` — 패키지/인터프리터 형식(rpm/deb/dmg/whl/jar/pex/wasm)

`x eget fit`와의 관계: fit은 슬롯 기준(슬롯당 하나의 에셋), assetfit은 에셋 기준(에셋당 하나의 라벨)이다. 같은 릴리스라도 다른 관점이다.

기본 yml은 평면 배열(tsv와 동일한 필드)이다. `--verbose`를 쓰면 `eget/collectedAt/assets[]` 아래로 감싸진다.

통계 도구용: 에셋별 커버리지 — 어떤 프로젝트가 어떤 런타임을 배포하는지, 어디에 universal 바이너리가 있는지 등.
:::


## 예시

ripgrep의 모든 에셋에 fit(플랫폼 슬롯)을 표시한다

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip은 .msi와 .tar.xz를 제공하며 각각 platform 또는 runtime으로 표시된다

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng는 .wasm을 제공한다(runtime/wasm으로 표시)

```sh
x eget assetfit quickjs-ng/quickjs
```

평면 yml 배열(tsv와 동일한 필드)

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

봉투형 yml (eget/collectedAt + assets[])

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## 사용법

```sh
x eget assetfit [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-t`, `--tag` | 릴리스 버전 태그를 지정한다 |
| `--pre-release` | 프리릴리스 버전 허용 (--tag 를 지정하지 않은 경우에만) |
| `--verbose` | yml은 평면 배열 대신 봉투 형식(eget/collectedAt + assets[])을 사용한다 |
