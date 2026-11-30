---
url: /ko/mod/pip.md
---
# x pip

강화된 pip 명령


::: info 'pip' 옵션을 확장합니다.
공식 웹사이트 https://pip.pypa.io/en/stable/ 을 참고하세요.

자세한 내용은 `x pip help` 를 참조하세요.
:::


## 사용법

```sh
x pip [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `pip` 하위 명령 또는 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | 대화형 UI를 사용하여 설치할 앱 선택 |
| [x pip install](#x-pip-install) | 패키지 설치 |
| [x pip audit](#x-pip-audit) | 알려진 취약점이 있는 패키지를 찾기 위해 Python 환경 검사 |


### x pip --nv

대화형 UI를 사용하여 설치할 앱 선택


- **사용법**:

```sh
x pip --nv
```

### x pip install

패키지 설치


- **사용법**:

```sh
x pip install <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 애플리케이션 이름 |


### x pip audit

알려진 취약점이 있는 패키지를 찾기 위해 Python 환경 검사


- **사용법**:

```sh
x pip audit
```