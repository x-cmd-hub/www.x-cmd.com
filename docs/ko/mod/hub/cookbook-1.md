---
url: /ko/mod/hub/cookbook-1.md
---

# USB도 Git도 필요 없습니다 — 스크립트를 클라우드에 두고, x me:script.sh로 어디서나 실행

한 머신에서 스크립트를 완성했고, 다른 머신에서는 터미널을 열어 `x me:dev.sh`만 실행하면 그대로 이어서 작업할 수 있습니다. USB 드라이브도, Git도, 번거로움도 없습니다 — 그 머신에 x-cmd만 있으면 스크립트가 그 자리에 기다리고 있습니다.

`x hub`가 제공하는 것이 바로 그것입니다. 스크립트를 클라우드에 두고, 명령 하나로 실행합니다.

## 빠른 시작

### 1단계: 로그인

```bash
x hub login
```

GitHub 또는 WeChat 로그인을 지원합니다. 처음 사용할 때 계정이 자동으로 생성됩니다.

### 2단계: 스크립트 올리기

```bash
x hub file put example.sh me:example.sh
```

로컬의 `example.sh`를 클라우드의 `me:example.sh` 경로로 올립니다(`me:`는 사용자 이름의 줄임말입니다).

### 3단계: 클라우드에서 가져와 실행하기

```bash
x me:example.sh
```

x-cmd가 자동으로 스크립트를 클라우드에서 가져와 로컬에서 실행합니다. 로컬 스크립트를 실행하는 것과 똑같은 느낌입니다.

## 자주 묻는 질문

### Q: 클라우드 파일 경로는 어떻게 동작하나요?

`me:example.sh`에서 `me:`는 사용자 이름의 줄임말로, `your-username:example.sh`와 같습니다. 동료와 공유할 때는 `me`를 실제 사용자 이름으로 바꾸세요(예: `u-123456:example.sh`).

### Q: 동료에게 x-cmd가 없는데 제 스크립트를 실행하게 하려면요?

설치하라고 안내하면 됩니다. 명령 하나면 됩니다:

```bash
eval "$(curl https://get.x-cmd.com)"
```

설치하고 나면 `x u-xxx:script.sh`로 제 스크립트를 실행할 수 있습니다.

### Q: private 파일과 public 파일은 어떻게 다른가요?

업로드는 기본이 private입니다(본인만 볼 수 있습니다). 공유하려면 업로드할 때 `--public`을 추가하세요:

```bash
x hub file put --public example.sh me:example.sh
```

주의: `--public`으로 올려도 `x me:script.sh`를 실행할 수 있는 건 본인뿐입니다. 동료에게 스크립트를 실행하게 하려면 사용자 이름을 알려 주셔야 합니다.
