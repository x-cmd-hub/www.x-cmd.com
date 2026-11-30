---
url: /ko/mod/codex/cookbook-4.md
---

# `x codex skill` - 커뮤니티의 지혜를 모아, AI 어시스턴트가 파싱과 자동화 역량을 즉시 익히게 합니다

**Skill** 은 AI 어시스턴트 역량의 확장입니다. 대규모 모델을 "뇌"라고 보면 Skill 은 그 "공구함"입니다. x codex skill 명령을 통해 x-cmd 커뮤니티에서 준비된 스킬(문서 파싱, 코드 분석, API 호출 등)을 빠르게 얻어 작업 흐름에 끊김 없이 녹여 넣을 수 있습니다.

## 스킬 둘러보기: 커뮤니티의 지혜 탐색

시작하기 전에 x-cmd 커뮤니티에 미리 준비된 스킬 라이브러리를 둘러볼 수 있습니다. 이 스킬들은 다양한 생산성 시나리오를 위해 깊이 다듬어진 것들입니다.

```bash
# 커뮤니티가 공유한 Agent Skills 목록 조회
x codex skill ll
```

![1](/ko/image/mod/codex.4_1.webp)

- 식별자 확인: 목록에는 anthropics/docx(Word 파싱)나 anthropics/frontend-design(프런트엔드 디자인) 같은 식별자가 표시됩니다.

- 상세 보기: 이 명령으로 현재 작업에 맞는 Skill 을 빠르게 찾을 수 있습니다.

## 스킬 설치하기: Plug and Play

프로젝트에 맞는 스킬을 찾았다면 add 명령으로 "원클릭 강화"를 달성하세요.

```bash
# docx 심층 파싱 스킬을 현재 프로젝트에 추가
x codex skill add anthropics/docx
```

- 자동 처리: 이 명령은 `.codex/skills` 디렉터리를 자동으로 만들고 anthropics/docx 스킬 관련 파일을 그 안으로 내려받습니다.
- 무설정 로딩: 전역 설정을 고칠 필요가 없습니다. x codex 를 실행하면 AI 가 이 디렉터리를 자동으로 훑어 관련 역량을 "각성"시킵니다.

## 스킬 관리하기: 프로젝트 가볍게 유지하기

프로젝트가 변하면서 도구함을 정리하거나 갱신할 필요가 생깁니다.

### 설치된 스킬 보기

현재 프로젝트 환경에서 AI 가 어떤 "초능력"을 갖게 되었는지 확인해 보세요:

```bash
x codex skill ls
```

### 불필요한 스킬 제거하기

AI 가 단순한 작업을 처리할 때 스킬이 너무 많으면 방해가 됩니다. 프로젝트를 깔끔하게 유지하세요:

```bash
x codex skill rm anthropics/docx
```

## 자주 묻는 질문 (FAQ)

### Q: 스킬을 사용자 정의할 수 있나요?

물론입니다! `.codex/skills` 아래에 폴더를 만들고 실행 스크립트와 SKILL.md 를 작성하면 됩니다.

### Q: GitHub URL 로 직접 스킬을 추가할 수 있나요?

`x codex skill add` 명령은 계속 발전하고 있어, 앞으로 GitHub URL 이나 비공개 Git 저장소 주소로 스킬을 직접 추가할 수 있게 될 예정입니다.
