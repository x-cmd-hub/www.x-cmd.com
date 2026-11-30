---
url: /ko/mod/python.md
---
# x python

강화된 python 명령


::: info 'python' 옵션을 확장합니다.
자세한 내용은 https://docs.python.org/ 웹사이트를 참조하세요.

자세한 내용은 `x python --help` 명령을 참조하세요.
:::

## 소개



Python 모듈은 명령줄에서 Python 사용자의 경험을 개선하는 데 전념합니다.



## 일관성 추구



우리는 Python 명령과 일관성을 유지하려고 노력합니다. 다만 다음과 같은 개선 사항으로 차이가 생길 수 있습니다:


1. `x python me:hi.py`: Python 모듈은 파일을 실행하기 전에 hub에서 로컬 디렉터리로 내려받으려고 시도합니다.
2. 1번의 개선으로 인해, 현재 폴더에 있는 `me:hi.py` 파일을 실행하려면 앞에 `./`를 붙여야만 합니다: `x python ./me:hi.py`.
3. 디렉터리 이름에 ":"가 들어가는 경우는 극히 드물다고 보고 이렇게 설계했습니다.



## GPT 기능 더하기



Python 명령으로 어떤 기능을 구현하고 싶다면 "co"(copilot, `,`로 약칭)를 쓸 수 있습니다. 예를 들어 `x python , How to set up an HTTP server to serve all contents located in $HOME`는 `python -m http.server --directory "$HOME"`를 반환합니다.



해당하는 코드를 조회해야 한다면 "coco"(code copilot, `,,`로 약칭)를 쓸 수 있습니다:


1. `x python ,, Put file names in $HOME directory into a dict`.
2. 문법이 올바른지 확인하기 위해 로컬 Python 인터프리터로 린팅을 실행합니다. 문제가 있으면 사용자가 문제를 코드로 묶어 GPT에 돌려 다시 질문할 수 있습니다.

## 사용법

```sh
x python <#1> <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | python 스크립트 |
| `#n` | `python` 하위 명령 또는 옵션을 확장 |
