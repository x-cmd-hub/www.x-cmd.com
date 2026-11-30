---
url: /ko/mod/theme.md
---
# x theme

명령줄 프롬프트 테마를 사용하고 x 관련 모든 대화형 구성요소의 표시 스타일을 전역으로 관리합니다.

더 많은 테마를 온라인으로 보려면 https://x-cmd.com/theme/ 를 방문하세요.


::: tip
변수 `___X_CMD_THEME_RELOAD_DISABLE`은 테마를 로드할지 여부를 제어합니다
:::


## 예시

테마 미리보기 클라이언트를 열어 테마 선택

```sh
x theme
```

현재 사용 중인 테마 설정을 확인한다.

```sh
x theme current
```

'robby' 테마를 프롬프트 테마로 사용하고 설정

```sh
x theme use robby
```

현재 테마에서 세대 축제 이모지를 사용해 본다

```sh
x theme feature try emoji -t festival
```

transient 기능이 기본적으로 활성화되도록 전역 테마 feature 설정

```sh
x theme feature use transient_enable always
```

transient 기능이 기본적으로 비활성화되도록 전역 테마 feature 설정

```sh
x theme feature use transient_enable never
```
## 소개



`theme` 모듈은 모든 `x` 관련 위젯의 표시 스타일을 전역적으로 관리하는 데 쓰입니다. x-cmd 의 호환성과 마찬가지로 `theme` 은 ash, dash, bash, zsh 에서 쓸 수 있습니다.



`theme` 에서 설정한 테마는 명령줄 프롬프트의 표시에만 영향을 주는 것이 아니라, x-cmd 가 제공하는 인터랙티브 위젯의 색상 테마에도 영향을 줍니다. 예를 들어 x-cmd 에서 자주 쓰는 테이블 위젯의 색상 테마가 `theme` 의 테마 색에 맞춰 함께 바뀝니다.



명령줄 표시를 개선하는 좋은 방법은 이미 많습니다. oh-my-zsh, oh-my-bash, zinit 같은 것들입니다.



`theme` 모듈을 구현하면서, 우리는 위 선행 프로젝트들을 기능 면에서 따라잡으려고 애쓸 뿐 아니라 `theme` 모듈이 환경을 어떻게 인식해야 조정을 이뤄 가장 좋은 사용자 경험을 제공할 수 있을지에 가장 큰 관심을 두었습니다.



성능 측면에서, Windows 에서 **MSYS** (예: git-for-windows) 를 쓸 때 나타나는 효율 문제를 이미 찾아내어 조정과 대응을 해 두었습니다.



## 환경 인식과 대응에서의 시도


1. 긴 경로 환경에서의 자동 줄바꿈 - 표시할 경로가 아주 길면 Prompt 가 자동으로 여러 줄로 나뉘어, 명령어 입력 시 가시성과 편안함을 확보합니다.
2. vscode, gnome (Ubuntu 의 기본 짙은 빨간 배경색을 가진 시스템 터미널), apple terminal 인지 감지해 명령줄 테마를 그에 맞게 바꿉니다.
3. htag (host tag) 로 로컬 서버가 프로덕션 환경인지 개발 환경인지 표시합니다. 자세한 내용은 htag `x htag --help` 를 참고하시고, 중요한 프로덕션 환경에는 알림을 제공합니다.
4. 터미널이 8색, 256색, 트루 컬러 중 무엇을 지원하는지 감지해 색상을 자동으로 조정합니다.
5. 프로젝트 폴더 종류(git? node? python?)에 따라 정보를 보여주거나 숨깁니다.



## 테마와 `l`



위에서 언급한 환경 인식 기능은 현재의 모든 테마 방식이 제공하지는 않습니다. 지금 이 기능들을 가장 완전하게 제공하는 기본 테마 방식은 `l` 입니다.



공식 `l` 시리즈 테마를 설계할 때의 설계 우선순위는 다음과 같습니다:
1. 명령어 조작 경험 (올바른 명령어를 빠르게 입력하도록 돕고, 명령어 결과와 완료 상태를 분명하게 확인하게 합니다).
2. 여러 기본 터미널에서의 생존력 (시스템의 8색을 기준으로 설계해 효과를 단순하게 하고 시스템 성능에 대한 부담을 줄였습니다).
3. 장기 사용에서의 편안함이 시각적 효과보다 우선입니다.



## 커스텀 테마



구성 가능성도 생각해 왔지만, 아직 관찰과 조정이 이어지는 중이라 먼저 제공되는 테마를 쓰시길 권합니다. 테마를 직접 customization하고 싶은 사용자에게는 세 가지 디자인 옵션을 제공합니다:
1. 환경 변수를 이용해 테마를 기반으로 색상 체계를 커스텀합니다.
2. 테마를 기반으로 특정 함수를 다시 구현해 위젯 표시를 커스텀합니다.
3. 테마 함수를 다시 정의해 새 테마를 만들되, 공식 테마 위젯 함수는 그대로 재사용할 수 있습니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x theme ls](/ko/mod/theme/ls.md) | 모든 테마 나열 |
| [x theme use](/ko/mod/theme/use.md) | 명령줄 프롬프트 테마를 전역으로 사용 |
| [x theme unuse](/ko/mod/theme/unuse.md) | 테마 설정을 해제 |
| [x theme try](/ko/mod/theme/try.md) | 현재 세션에서 테마 사용해 보기 |
| [x theme untry](/ko/mod/theme/untry.md) | 'try' 명령으로 설정된 테마 해제 |
| [x theme update](/ko/mod/theme/update.md) | 테마 리소스 팩 업데이트 |
| [x theme font](/ko/mod/theme/font.md) | font 모듈을 사용하여 글꼴 다운로드 |
| [x theme current](/ko/mod/theme/current.md) | 현재 사용 중인 프롬프트 테마 표시 |
| [x theme feature](/ko/mod/theme/feature.md) | 현재 테마의 feature 관리 |
| [x theme statusline](/ko/mod/theme/statusline.md) | Claude Code의 상태 줄 구성요소 관리 |
