---
url: /ko/mod/cd/--relm.md
---
# x cd --relm

relm 관리


::: tip relm 이름 [ws&#124;git&#124;nm&#124;lm]은(는) 이미 사용 중입니다.
:ws   현재 .x-cmd 워크스페이스 루트 디렉터리를 가리킵니다

  :git  현재 .git 디렉터리를 가리킵니다

  :nm   현재 .node_modules 디렉터리를 가리킵니다

  :lm   현재 .lua_modules 디렉터리를 가리킵니다
:::


## 예시

환경에 정의된 모든 relm 값 나열하기

```sh
c -r ls
```

git 이라는 이름의 relm 디렉터리 가져오기

```sh
c -r get git
```

사용자 정의 경로의 별칭을 정의하고 해당 디렉터리로 이동하기

```sh
c -r set t /path/to/directory
c :t

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | 사전 정의된 relm과 사용자 정의 relm 나열하기 |
| [x cd --relm set](#x-cd-relm-set) | 사용자 정의 relm 디렉터리 설정하기 |
| [x cd --relm get](#x-cd-relm-get) | 지정된 relm 디렉터리 가져오기 |
| [x cd --relm rm](#x-cd-relm-rm) | 지정된 relm 디렉터리 삭제하기 |
| [x cd --relm cd](#x-cd-relm-cd) | 지정된 relm 디렉터리로 이동하기 |


### x cd --relm ls

사전 정의된 relm과 사용자 정의 relm 나열하기


- **사용법**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

사용자 정의 relm 디렉터리 설정하기


- **사용법**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | relm 이름 |
| `#2` | 디렉터리 경로 |


### x cd --relm get

지정된 relm 디렉터리 가져오기


- **사용법**:

```sh
x cd --relm|-r get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | relm 이름 |


### x cd --relm rm

지정된 relm 디렉터리 삭제하기


- **사용법**:

```sh
x cd --relm|-r rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | relm 이름 |


### x cd --relm cd

지정된 relm 디렉터리로 이동하기


- **사용법**:

```sh
x cd --relm|-r cd <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | relm 이름 |
