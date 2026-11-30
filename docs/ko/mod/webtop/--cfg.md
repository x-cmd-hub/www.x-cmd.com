---
url: /ko/mod/webtop/--cfg.md
---
# x webtop --cfg

설정 관리

## 예시

기본 Ubuntu 시스템 환경과 KDE 데스크톱 환경 설정하기

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

모든 설정 보기

```sh
x webtop --cfg cat
```

## 사용법

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | 설정 항목 출력 |
| [x webtop --cfg set](#x-webtop-cfg-set) | Webtop 컨테이너의 시작 설정 구성 |
| [x webtop --cfg get](#x-webtop-cfg-get) | webtop 설정 출력 |


### x webtop --cfg cat

설정 항목 출력


- **사용법**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Webtop 컨테이너의 시작 설정 구성


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | 시스템 환경 |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | 데스크톱 환경 |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | 시간대 |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | 로케일(기본 언어 제어에 사용) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | HTTP 기본 인증 사용자 이름(기본값은 abc) |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | HTTP 기본 인증 비밀번호(기본값은 abc). 설정하지 않으면 인증하지 않음 |


### x webtop --cfg set os=

시스템 환경


- **사용법**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

데스크톱 환경


- **사용법**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

시간대


- **사용법**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

로케일(기본 언어 제어에 사용)


- **사용법**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

HTTP 기본 인증 사용자 이름(기본값은 abc)


- **사용법**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

HTTP 기본 인증 비밀번호(기본값은 abc). 설정하지 않으면 인증하지 않음


- **사용법**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

webtop 설정 출력


- **사용법**:

```sh
x webtop --cfg|cfg get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설정 키<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
