---
url: /ko/mod/hub/cookbook-3.md
---

# x hub 셀프 호스팅

hub은 [x-cmd](https://x-cmd.com)의 클라우드 동기화·공유 서비스입니다. x-cmd는 **셀프 호스팅 패키지**를 함께 제공합니다. x-hub 백엔드와 프론트엔드를 나만의 Cloudflare 계정에 배포하면, 모든 데이터가 사용자의 CF 계정(D1 / R2 / KV) 안에 남습니다.

::: info 셀프 호스팅의 장점
- **무료 티어로 충분합니다**: Cloudflare 무료 플랜 + R2 무료 할당량(10GB 저장 공간)만으로 개인과 소규모 팀의 일상적인 사용을 감당할 수 있습니다
- **데이터가 사용자의 계정에 남습니다**: 모든 리소스가 사용자의 CF 계정 아래에 생성되어, 언제 대시보드에서 확인하고 관리할 수 있습니다
:::

## 1. 사전 준비

::::ol
:::li Cloudflare 계정 준비
무료 플랜이면 충분합니다. 계정이 없다면 [dash.cloudflare.com](https://dash.cloudflare.com)에서 Cloudflare 계정을 등록하세요.
:::

:::li R2 스토리지 활성화(1회, 약 1분)
hub은 파일을 R2에 저장하므로 새 계정은 한 번 활성화해야 합니다 — 그 뒤로는 신경 쓸 일이 없습니다:

1. [dash.cloudflare.com](https://dash.cloudflare.com)에 로그인하고 왼쪽 사이드바에서 **Storage & Databases → R2 Object Storage**를 엽니다
2. 안내에 따라 활성화합니다. — **무료 할당량에는 10GB 저장 공간과 월 100만 건의 Class A 작업이 포함되며, 개인 사용에는 충분합니다**
:::
::::

## 2. 빠르게 시작하기

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip 스크립트를 먼저 확인하고 싶거나 다운로드가 안 될 때는?
플랫폼에 맞는 패키지(`vX.Y.Z_<os>_<arch>.tar.gz`)를 [Releases](https://github.com/x-cmd-hub/x-hub/releases)에서 받아 압축을 풀고 `bash deploy.sh`를 실행하세요 — 나머지 흐름은 동일합니다.
:::

## 3. 배포 후 확인

```bash
# 백엔드 헬스 체크 (배포가 끝나면 URL이 출력됩니다)
curl https://<worker-url>/ping
# {"ping":"pong"} 가 반환되어야 합니다

# 프론트엔드: 배포 마지막에 출력되는 Pages URL을 브라우저로 엽니다
```

두 확인 모두 통과하면 배포는 끝난 것입니다 — 남은 섹션은 필요에 따라 읽으세요.

## 브라우저를 열 수 없을 때? (컨테이너 / 서버)

일반적인 배포는 브라우저를 열어 Cloudflare에 로그인하고 권한을 승인합니다. 컨테이너 / VM / 서버에는 브라우저가 없으므로 대신 **API 토큰**을 쓰면 됩니다.

::::ol
:::li 토큰 관리 페이지 열기
[dash.cloudflare.com](https://dash.cloudflare.com)에 로그인 → 왼쪽 사이드바 **Manage Account → Account API Tokens** → 오른쪽 위 **Create Token**.
:::

:::li 사용자 지정 토큰 만들기
위쪽의 템플릿 목록은 건너뛰고 **Create Custom Token → Get started**로 내려가, 토큰에 이름을 붙이세요(예: `x-hub-deploy`).
:::

:::li 권한 설정하기
빠른 방법: **Read/Write all resources**(전체 읽기/쓰기)를 고릅니다. 이 토큰은 임시이므로 배포가 끝나면 삭제하세요(아래 참고 사항 참조).
:::

:::li 토큰을 발급하고 사용하기
토큰을 만든 뒤 API 토큰을 복사하세요(한 번만 표시됩니다). 그다음 컨테이너 / VM에서:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details 고급: 최소 권한 원칙
전체 접근 권한을 주고 싶지 않다면, Permissions 항목에서 아래 표의 각 행을 하나씩 추가하세요(마지막 행은 사용자 지정 도메인을 쓸 때만 필요합니다):

| # | 범위 | 리소스 | 액션 |
|---|-------|----------|--------|
| 1 | Account | Workers Scripts | Edit |
| 2 | Account | Workers KV Storage | Edit |
| 3 | Account | Workers R2 Storage | Edit |
| 4 | Account | D1 | Edit |
| 5 | Account | Pages | Edit |
| 6 (optional) | Zone | Workers Routes | Edit |

어떤 행이라도 빠지면 해당 단계에서 권한 오류가 납니다(예: D1이 없으면 데이터베이스가 없는 셈입니다).
:::

::: warning
토큰이 새어 나가면 계정 권한이 새어 나간 것과 같습니다. 사용이 끝나면 토큰 관리 페이지에서 롤(재발급)하거나 삭제하세요.
:::

## 4. 사용자 지정 설정

배포하기 전에 패키지 안의 `deploy.conf`를 편집하세요(그다음 `bash deploy.sh`를 다시 실행해 적용합니다):

| 옵션 | 기본값 | 설명 |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | 백엔드 Worker 서비스 이름(소문자/숫자/하이픈) |
| `SHARE_DOMAIN` | 비어 있음 | Cloudflare에서 호스팅하는 루트 도메인. 비워 두면 배포 중 입력을 요청합니다 |
| `PAGES_PROJECT` | 비어 있음 | 프론트엔드 Pages 프로젝트 이름. 비워 두면 배포 중 입력을 요청합니다(기본값 `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | 사용자별 월 트래픽 제한(1GB) |
| `R2_BUCKET` | `x-hub-files` | R2 버킷 이름(이름이 같은 버킷이 있으면 재사용) |
| `D1_NAME` | `x-hub-db` | D1 데이터베이스 이름(이름이 같은 데이터베이스가 있으면 재사용) |

### 도메인에 관하여 (SHARE_DOMAIN)

**왜 도메인을 설정하나요**: 영향을 받는 기능은 **서브도메인 공유** 하나뿐입니다. 설정하면 모든 사용자가 `username.your-domain`(예: `alice.example.com`)에 개인 공유 페이지를 갖게 됩니다. 이를 위해 Worker에 `*.domain` 와일드카드 라우트를 연결해야 하는데, 이는 Cloudflare에서 호스팅되는 도메인에서만 가능합니다. `workers.dev`는 지원하지 않습니다. 사용자 지정 도메인을 쓰면 주소도 더 깔끔해지고(`api.domain` / `hub.domain`), `workers.dev` / `pages.dev` 같은 공개 도메인에 대한 의존(일부 네트워크에서 차단됨)도 사라집니다.

**도메인이 없는 경우**: 모든 기능이 동작합니다. 백엔드는 `<worker>.workers.dev`, 프론트엔드는 `<project>.pages.dev`에서 돌아가고, 동기화, 파일, `/s/:id` 경유 공유를 포함한 모든 핵심 기능이 잘 작동합니다 — 서브도메인 공유만 쓸 수 없습니다. 나중에 도메인을 사면 Cloudflare에 호스팅하고 `SHARE_DOMAIN`을 설정한 뒤 `bash deploy.sh`를 다시 실행하면 됩니다.

**도메인이 있는 경우**: 먼저 도메인을 Cloudflare에 호스팅하세요(대시보드 → Add a Site, 그다음 안내에 따라 등록기관의 네임서버를 CF가 지정한 것으로 바꾸면 됩니다), 그다음 `SHARE_DOMAIN`을 루트 도메인으로 설정하세요 — 배포 스크립트가 와일드카드 라우트와 서브도메인 주소를 자동으로 구성합니다.

## 5. 업그레이드

[Releases](https://github.com/x-cmd-hub/x-hub/releases)에서 새 패키지를 받아 압축을 풀고, 새 디렉터리에서 배포를 다시 실행하세요:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # 기존 Worker가 감지되면 "update code"를 선택하세요 — 데이터는 모두 보존됩니다
```

새 디렉터리에 기존 설정이 없어도 괜찮습니다. 스크립트가 계정 안의 기존 배포를 자동으로 찾아 모든 리소스를 재사용합니다.

## 6. 자주 묻는 질문

:::details 프론트엔드 CORS 오류 {open}
배포 디렉터리의 `wrangler.toml`에 있는 `ALLOWED_ORIGINS`에 프론트엔드 도메인이 포함되어 있는지 확인하세요. 빠져 있다면 추가하고 `bash deploy.sh`를 다시 실행하세요.
:::

:::details 이메일 인증 링크가 404를 반환함 {open}
`grep FRONT_END_URL wrangler.toml`을 실행하세요. 값은 `https://<pages-project>.pages.dev`여야 합니다(프론트엔드 주소이며 API 주소가 아닙니다). 틀렸다면 수정하고 `bash deploy.sh`를 다시 실행하세요.
:::

:::details R2 오류 10042 / R2 활성화 안내 {open}
CF 계정에 아직 R2가 활성화되지 않았습니다: 대시보드 → R2 Object Storage → 활성화한 뒤 배포 스크립트를 다시 실행하세요.
:::

## 지원 및 피드백

- 이슈 신고: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- 더 많은 문서는 배포 패키지 안의 `deploy/docs/`와 `docs/`에 있습니다
