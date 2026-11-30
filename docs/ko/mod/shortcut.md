---
url: /ko/mod/shortcut.md
---
# x shortcut

한 번 설정하면 영구적으로 적용됩니다. ash, bash, csh, dash, elvish, fish, nu, xonsh 등 주요 셸을 지원합니다.

`xd`로 `x docker`를, `ll`로 `ls -lah`를 대체하듯 긴 명령어를 짧은 이름으로 설정할 수 있습니다.


::: tip
- 바로가기는 YAML 설정 파일에 저장되며 셸별 코드로 컴파일됩니다
- `x shortcut set --x-cmd <cmd>` 로 x-cmd 연동 바로가기를 만듭니다
- `x shortcut compile <shell>` 로 셸별 별칭 코드를 생성합니다
- `x shortcut ls` 로 모든 바로가기를 봅니다
:::


## 예시

xd 를 x docker 의 바로가기로 설정

```sh
x shortcut set --x-cmd docker xd
```

ll 를 ls -lah 의 바로가기로 설정

```sh
x shortcut set --cmd 'ls -lah' ll
```

모든 바로가기 나열

```sh
x shortcut ls
```

사람이 읽기 쉬운 형식으로 설정 보기

```sh
x shortcut get --format human <name>
```

mac 바로가기 삭제

```sh
x shortcut unset mac
```

mac 바로가기 활성화

```sh
x shortcut enable mac
```

mac 바로가기 비활성화

```sh
x shortcut disable mac
```

바로가기 m 의 이름을 mcli 로 변경

```sh
x shortcut rename m mcli
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shortcut set](/ko/mod/shortcut/set.md) | 바로가기 이름과 대상 명령 문자열을 설정 |
| [x shortcut unset](/ko/mod/shortcut/unset.md) | 바로가기 삭제 |
| [x shortcut get](/ko/mod/shortcut/get.md) | 바로가기 설정 내용 가져오기 |
| [x shortcut cat](/ko/mod/shortcut/cat.md) | 바로가기 설정 파일 내용 보기 |
| [x shortcut init](/ko/mod/shortcut/init.md) | 현재 환경에서 사용할 수 있는 바로가기를 초기화 |
| [x shortcut ls](/ko/mod/shortcut/ls.md) | 모든 바로가기 나열 |
| [x shortcut rename](/ko/mod/shortcut/rename.md) | 바로가기 이름 바꾸기 |
| [x shortcut disable](/ko/mod/shortcut/disable.md) | 바로가기 비활성화 |
| [x shortcut enable](/ko/mod/shortcut/enable.md) | 바로가기 활성화 |
| [x shortcut compile](/ko/mod/shortcut/compile.md) | 바로가기 설정을 셸별 코드 파일로 컴파일 |
| [x shortcut default](/ko/mod/shortcut/default.md) | 기본 바로가기 설정 파일을 사용하도록 재설정 |
| [x shortcut default_merge](/ko/mod/shortcut/default_merge.md) | 기본 바로가기 설정 파일과 병합 |
