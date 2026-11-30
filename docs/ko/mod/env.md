---
url: /ko/mod/env.md
---
# x env

사용자 환경에서 패키지, 프로그래밍 언어 런타임, CLI 도구를 관리합니다. 여러 버전 전환, 임시 사용, 환경 변수 주입, 가비지 컬렉션을 지원합니다


::: tip
`x env use` 명령을 입력하여 env 모듈의 대화형 app을 사용합니다.
:::


## 예시

대화형 app을 사용하여 패키지를 확인하고 다운로드한다

```sh
x env
```

node의 사용 가능한 모든 버전을 나열한다

```sh
x env ls -a node
```

현재 셸 세션에서 node의 기본 버전을 사용한다

```sh
x env try node
```

현재 사용자 환경에서 node의 기본 버전을 사용하도록 설정한다

```sh
x env use node
```

대화형 app을 사용하여 설치된 소프트웨어를 제거한다

```sh
x env gc
```

node v18.12.0로 helloworld.js 파일 실행

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## 소개



`env` 모듈은 `pkg` 모듈(X의 패키지 관리 모듈)을 토대로 만들어졌습니다. 개발 환경과 의존성을 관리하기 위한 도구로, `x`를 통해 내려받은 모든 소프트웨어, plugin, 언어의 버전과 환경을 전역적으로 관리하도록 설계되었습니다.



대부분의 주류 환경 관리 도구는 node의 nvm, Ruby의 rvm, Python의 pyenv처럼 특정 언어에 맞춰져 있습니다. 언어마다 서로 다른 도구를 설치해야 해서 복잡도가 더해지고 학습 곡선도 가팔라집니다.



이런 이유로 우리는 자체 환경 관리 모듈을 만들었습니다. `env`를 쓰면 `x`로 내려받은 여러 언어와 소프트웨어를 한꺼번에 관리할 수 있습니다. 프로젝트마다 환경 설정을 편하게 전환할 수 있고, 프로젝트 간 격리도 유지되며, 프로젝트 의존성 공유도 쉬워집니다.



`env` 모듈을 구현할 때 우리는 주류 환경 관리 도구를 참고하는 것에서 그치지 않고, 비전역 환경에서 서로 다른 버전을 빠르게 쓰고 전환하는 방법도 중시했습니다. `advise` 모듈과 `tui` 모듈을 결합해 더 좋은 사용 경험을 만들었습니다.



## 전역 환경과 비전역 환경의 구현



**전역 환경:**

심볼릭 링크를 사용해 해당 환경이 현재 세션과 이후 세션 모두에서 쓰이도록 합니다. `x env use {candidate}` 또는 `x env use {candidate}={version}` 으로 사용할 수 있습니다.



**비전역 환경:**
1. 비전역 환경의 첫 번째 방식은 환경 변수를 추가하는 것으로, 현재 세션에서만 유효합니다. `x env try {candidate}` 또는 `x env try {candidate}={version}` 으로 사용할 수 있습니다.
2. 두 번째 비전역 방식은 특정 프로젝트나 파일에 대응하며, 그 프로젝트나 파일을 실행할 때만 특정 환경을 사용합니다. 기록과 복원 방식을 사용합니다. `x env exec {candidate}={version} -- {command}` 으로 사용할 수 있습니다.
3. 그 밖에 함수에 환경 변수를 주입하는 비전역 방식도 제공합니다. `x {candidate}` 로 사용할 수 있습니다.



## 그 밖의 유사한 작품 (세 가지로 분류)


- **권한 불필요, 사용자 디렉터리에 설치:**
   - 예시:
      1. `x-cmd`의 `pkg/env`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - 장점:
      1. root나 특별한 권한이 필요 없어 시스템 안전성이 크게 개선됩니다.
      2. 현재 사용자, 나아가 현재 shell 세션에만 제한되어 시스템 안정성이 높아집니다.
      3. 여러 버전과 소프트웨어 조합이 공존할 수 있습니다.
   - 단점:
      1. 사용자가 여러 명이면 같은 소프트웨어를 사용자마다 따로 설치해야 해서 저장 공간을 더 차지합니다. `pkg/env`는 안전성을 지키면서 일정 수준의 공유를 실현할 수 있는 추가 절차를 제공합니다.
      2. 시스템 라이브러리나 특정 시스템에 의존하지 않기 때문에 일부 소프트웨어에서는 성능이나 사용성이 손실될 수 있습니다.
      3. 컴파일에 상대 경로 의존성을 쓰기 때문에 동적 링크 라이브러리를 쓰는 전통적인 소프트웨어에서는 조정이 필요하고, 알 수 없는 버그가 생길 수도 있습니다.
   - Scoop과 Asdf에 대한 보완적인 장점:
      - ash와 dash에서 쓸 수 있어 Alpine과 호환됩니다.
      - 중국 네트워크에서의 다운로드에 최적화되어 있습니다.
      - 다른 x-cmd 모듈과 결합하면 특별한 장점이 더 생깁니다.
   - 그래서 우리는 이 두 모듈을 도입해 asdf와 scoop을 빠르게 설치하고 쓸 수 있게 했고, 명령어 자동 완성도 함께 넣었습니다.
      1. asdf - 클릭해서 asdf 모듈에 기울인 노고를 확인하세요.
      2. scoop: 눈여겨볼 만한 점이 있습니다. scoop은 PowerShell로 작성되어 있습니다. 사용자는 WSL이나 gitbash에서 scoop 모듈을 사용해 Windows식 소프트웨어를 바로 설치할 수 있습니다.


- **매니저 자체는 권한 설치가 필요하지만, 소프트웨어 설치는 필요 없는 경우:**
  1. chocolatey
     - 우리가 제공하는 `choco` 모듈은 제가 처음 쓰던 Windows 패키지 매니저(2016)에 대한 오마주입니다.
  2. nix, guix, brew:
     - Nix, Guix, Brew는 매우 성공적이고 영향력 있는 솔루션이며, x-cmd는 계속해서 이들로부터 배우려 합니다.
     - [proxy 모듈](/ko/mod/proxy.md)을 통해 중국 지역의 사용자 경험을 개선합니다.
     - [install 모듈](/ko/install/.md)을 통해 자주 쓰는 패키지 이름을 통일해, 여러 시스템을 오가는 개발자의 걱정을 덜어 줍니다.


- **시스템에 내장된 패키지 매니저 (권한 설치 필요):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - 이 솔루션들은 연구할 계획입니다. 앞에서 말했듯이, 더 나은 경험을 위해 [proxy 모듈](/ko/mod/proxy.md)과 [install 모듈](/ko/install/.md)을 사용하는 것을 도와 드리겠습니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x env try](/ko/mod/env/try.md) | 현재 셸 세션에서 지정한 패키지를 임시로 사용합니다. `x pkg try` 기반입니다. |
| [x env untry](/ko/mod/env/untry.md) | 현재 셸 세션에서 지정한 패키지를 제거합니다. `x pkg untry` 기반입니다. |
| [x env use](/ko/mod/env/use.md) | 지정한 패키지를 사용자 환경에 추가합니다. `x pkg use` 기반입니다. |
| [x env unuse](/ko/mod/env/unuse.md) | 사용자 환경에서 지정한 패키지를 제거합니다. `x pkg unuse` 기반입니다. |
| [x env upgrade](/ko/mod/env/upgrade.md) | 사용자 환경의 패키지를 'default' 버전으로 업그레이드합니다. `x pkg upgrade` 기반입니다. |
| [x env boot](/ko/mod/env/boot.md) | 지정한 pkg 애플리케이션에 해당 환경 변수를 주입합니다. 예를 들어 java의 JAVA_HOME |
| [x env unboot](/ko/mod/env/unboot.md) | `env boot` 명령이 주입한 환경 변수를 지웁니다 |
| [x env gc](/ko/mod/env/gc.md) | 활성 패키지나 의존성에 영향을 주지 않고 지정한 패키지(있는 경우)를 제거한 다음, 고아 패키지를 삭제하여 디스크 공간을 확보합니다. |
| [x env --app](/ko/mod/env/--app.md) | 대화형 app을 사용하여 패키지를 확인하고 설치한다 |
| [x env ls](/ko/mod/env/ls.md) | 사용 중이거나 사용 가능한 후보 버전을 나열한다 |
| [x env ll](/ko/mod/env/ll.md) | 모든 소프트웨어 패키지와 분류를 표시한다 |
| [x env la](/ko/mod/env/la.md) | 지정한 패키지의 사용 가능한 모든 버전을 나열한다 |
| [x env depend](/ko/mod/env/depend.md) | 패키지 의존성을 확인한다 |
| [x env which](/ko/mod/env/which.md) | 설치된 명령의 경로를 표시한다 |
| [x env exec](/ko/mod/env/exec.md) | 지정한 pkg 애플리케이션으로 실행 파일을 실행한다 |
| [x env var](/ko/mod/env/var.md) | 환경을 백업하거나 복구한다 |
