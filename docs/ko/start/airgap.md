---
url: /ko/start/airgap.md
---

# Air-Gap 설치

인터넷 접속 없이 x-cmd를 설치하는 방법은 두 가지입니다:

- **방법 1**: SSH 원클릭 배포 (외부 머신에 x-cmd가 설치돼 있는 경우)
- **방법 2**: 수동 설치 패키지 (외부 머신에 x-cmd가 없는 경우)

## 방법 1: SSH 원클릭 배포

이미 x-cmd를 쓰고 있다면 이 방법이 가장 빠릅니다.

::::ol
:::li 배포 명령어 실행
외부 머신에서 내부 대상 호스트로 밀어 넣습니다:

```bash
x ssh setup user@hostname
```

이 명령어는 자동으로 x-cmd 코드를 패키징하고 → SSH/SCP로 업로드하고 → 설치를 실행하고 → 시작 설정을 합니다.
:::

:::li 설치 확인
대상 머신에 SSH로 들어가 확인합니다:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip 사전 조건
- 외부 머신에 x-cmd가 설치돼 있음
- 대상 머신에 SSH로 접속 가능함
- 코드만 전달되며, 사용자 설정은 **전달되지 않음**
:::

## 방법 2: 수동 설치 패키지

아직 x-cmd가 없거나 내부 머신에 SSH로 접속할 수 없다면 설치 패키지를 쓰세요.

::::ol
:::li 다운로드, 전달, 설치
외부 머신에서 다운로드한 뒤 내부로 옮겨 설치합니다:

```bash
# 1. 외부 머신에서 다운로드
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. latest.tgz를 내부 머신으로 복사한 뒤 압축 풀고 설치
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li 설치 확인
shell 설정을 다시 불러옵니다:

```bash
source ~/.bashrc
x version
```
:::
::::

## 비교

| 항목 | 방법 1: SSH 배포 | 방법 2: 수동 패키지 |
|--------|-------------------------|--------------------------|
| 사전 조건 | 외부 머신에 x-cmd가 **있음** | 외부 머신에 x-cmd가 **필요 없음** |
| 네트워크 | SSH 필요 | 완전히 오프라인 |
| 단계 | 명령어 하나 | 다운로드 → 전달 → 압축 풀기 → 설치 |
| 활용 상황 | SSH로 접근 가능한 내부 머신 | 완전히 격리된 환경 |

## 설치 후 사용할 수 있는 기능

다음 기능은 완전히 오프라인에서도 동작합니다:

::::ul
:::li shell 경험
[theme](/ko/mod/theme.md) 커스터마이징, 스마트 Tab 완성, 문법 강조, 강화된 히스토리, 빠른 디렉터리 이동
:::

:::li 파일·시스템 도구
강화된 파일 목록([ls](/ko/mod/ls.md)), 경로 조작([path](/ko/mod/path.md)), 프로세스 확인([ps](/ko/mod/ps.md)), 디스크 사용량([df](/ko/mod/df.md))
:::

:::li 개발 도구
Git 강화([git](/ko/mod/git.md)), Git 설정([gitconfig](/ko/mod/gitconfig.md)), Git hook([githook](/ko/mod/githook.md)), Docker 단축 명령어([docker](/ko/mod/docker.md))
:::

:::li AI와 로컬 LLM
로컬 LLM 프레임워크 지원([llmf](/ko/mod/llmf.md)) — 로컬에 배포한 오픈소스 모델을 호출
:::
::::

:::warning 제한된 기능
다음 기능은 인터넷 접속이 필요합니다:
- 패키지 설치([env](/ko/mod/env.md), [install](/ko/mod/install.md))
:::

## 더 알아보기

- [모듈 시작하기](/ko/mod/get-started.md) — x-cmd 모듈 알아보기
- [테마 모듈](/ko/mod/theme.md) — 터미널 모양 설정
- [LLMF 모듈](/ko/mod/llmf.md) — 로컬 LLM 프레임워크 지원
