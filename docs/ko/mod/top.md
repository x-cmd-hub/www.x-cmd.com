---
url: /ko/mod/top.md
---
# x top

강화된 대화형 UI로 실시간 프로세스 정보를 표시합니다.

사용할 수 있으면 자동으로 bottom (btm)을 사용하여 더 나은 시각화를 제공합니다.

TTY가 아닌 환경에서는 시스템 top 명령으로 대체합니다.


::: tip 대화형 모드에서는 bottom이 자동으로 다운로드됩니다. 제거하려면 'x env gc bottom' 명령을 사용하십시오.
bottom에 대한 자세한 정보는 https://x-cmd.com/pkg/bottom 에서 확인하십시오.
:::


## 예시

예: bottom으로 대화형 프로세스 뷰어 실행

```sh
x top
```

예: bottom 프로세스 뷰어를 명시적으로 실행

```sh
x top btm
```

예: 시스템 top 명령을 직접 실행

```sh
x top --
```

예: bottom을 기본 모드로 실행

```sh
x top btm --basic
```

예: 출력이 파이프되는지 확인하고 시스템 top으로 대체

```sh
echo test | x top
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x top btm](/ko/mod/top/btm.md) | bottom 프로세스 뷰어 실행 |
| [x top --](/ko/mod/top/--.md) | 시스템 top 명령을 직접 실행 |
