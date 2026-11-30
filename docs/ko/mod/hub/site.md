---
url: /ko/mod/hub/site.md
---
# x hub site

AI 사이트 — Skill 템플릿 조회, AI 생성 웹페이지 생성 및 관리


::: tip Hub Site Phase 2는 Page→Entry(증분 추가) 모델을 사용합니다: 템플릿(HTML/CSS) + 데이터(엔트리 배열) + 이미지.
AI 에이전트의 일반적인 워크플로우:
1. `x hub site skill ls`를 실행해 사용 가능한 Skill 템플릿 목록을 가져옵니다
2. `x hub site skill info <skillId>`를 실행해 Skill의 프롬프트(content), entrySchema, 예시 HTML URL을 가져옵니다
3. Skill의 프롬프트를 바탕으로 단일 파일 HTML 페이지(또는 index.html이 포함된 ZIP)를 생성합니다
4. (선택) pageSchema에 맞춰 templateSchema JSON을 구성해 `--data`로 전달합니다
5. `x hub site create --skill <skillId> --title <title> [--data <json>] <file>`을 실행해 Page를 생성합니다
6. 출력에서 Share URL을 읽어 사용자에게 보여줍니다
7. 이후 내용을 추가할 때는 `x hub site entry add`, 이미지를 업로드할 때는 `x hub site media upload`, 템플릿을 교체할 때는 `x hub site template update`를 사용합니다



참고:
- 템플릿/이미지 파일당 최대 5MB, 엔트리 JSON당 256KB, ZIP 공유 패키지당 50MB
- 속도 제한: create page 10/min, 엔트리/미디어 작업 20/min, 템플릿 교체 5/min
- 엔트리 시스템 필드(entryId/createdAt/updatedAt)는 서버에서 생성되므로 전달해도 무시됩니다
- 템플릿 파일명은 평면 이름이어야 하며 `/`, `\`, `..`는 금지됩니다
:::

::: tip ZIP 파일 요구 사항: ZIP을 업로드할 경우 진입 페이지로 index.html을 포함해야 합니다.
단일 HTML 파일은 ZIP으로 묶지 않고 바로 업로드할 수 있습니다.
:::

::: tip `site create`와 `site template update`의 `--data` 인수는 페이지 템플릿 메타데이터를 위한 templateSchema
(JSON 문자열)로 사용되며, 생략할 수 있습니다. 엔트리 필드는 `site entry add --field key=value`로 전달하며

Skill의 entrySchema를 따라야 합니다.
:::


## 예시

사용 가능한 모든 Skill 템플릿 나열하기

```sh
x hub site skill ls
```

Skill &lt;skillId&gt;의 세부 정보 보기(프롬프트 및 스키마 포함)

```sh
x hub site skill info <skillId>
```

Skill 템플릿을 사용해 사이트(Page)를 만들고 HTML/ZIP 파일을 업로드하기

```sh
x hub site create --skill <skillId> --title <title> <file>
```

모든 사이트 나열하기

```sh
x hub site ls
```

사이트 세부 정보 및 엔트리 수 보기

```sh
x hub site info <siteId>
```

사이트 &lt;siteId&gt;에 엔트리 추가하기

```sh
x hub site entry add <siteId> --field text=<hello>
```

사이트 &lt;siteId&gt;의 모든 엔트리 나열하기

```sh
x hub site entry ls <siteId>
```

이미지를 사이트에 업로드하고 엔트리에서 참조할 수 있는 상대 경로 반환하기

```sh
x hub site media upload <siteId> <image>
```

사이트 템플릿 파일 교체하기(모든 엔트리 데이터 보존)

```sh
x hub site template update <siteId> <file>
```

사이트 &lt;siteId&gt; 삭제하기

```sh
x hub site rm <siteId>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | 사용 가능한 Skill 템플릿을 조회합니다. Skill는 특정 페이지 유형에 대한 AI 프롬프트(content),

페이지 스키마(pageSchema), 엔트리 스키마(entrySchema)를 정의합니다. 일반적인 Skill로 일기, 이력서, 포트폴리오 등이 있습니다.

Page을 만들기 전에 Skill를 선택해야 합니다. |
| [x hub site create](#x-hub-site-create) | AI가 생성한 HTML/ZIP 템플릿 파일을 업로드하고 공유 링크를 만들어 Page를 생성합니다.

먼저 `x hub site skill ls/info`로 Skill 템플릿을 선택해야 합니다.

성공하면 Page ID와 공유 URL을 반환합니다. 생성 후에는 `site entry add`로 데이터를 추가할 수 있습니다. |
| [x hub site ls](#x-hub-site-ls) | 현재 사용자의 모든 Page를 ID, 제목, Skill, 공유 URL, 마지막 수정 시간과 함께 나열하기 |
| [x hub site info](#x-hub-site-info) | 사이트 세부 정보를 보며 다음을 반환합니다:
- 기본 정보(ID, 제목, Skill, 공유 URL)
- templateSchema: 페이지 템플릿 설정(생성 시 설정한 경우에만 표시)
- entryCount: Page 내 엔트리 총수
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | 사이트를 삭제합니다. 소프트 삭제로 공유 링크가 즉시 무효화됩니다. 이 작업은 되돌릴 수 없습니다. |
| [x hub site template](#x-hub-site-template) | Page의 템플릿 파일(HTML/CSS 등)을 관리합니다. 템플릿을 교체해도 기존 엔트리에는 영향을 주지 않습니다. |
| [x hub site entry](#x-hub-site-entry) | Page의 엔트리(증분 데이터 레코드)를 관리합니다. 각 엔트리는 Skill의 entrySchema를 따르며,

Skill의 핵심 필드(text, mood, images 등)와 사용자 정의 필드를 포함하고, 시스템 필드 entryId/createdAt/updatedAt는 서버에서 생성됩니다. |
| [x hub site media](#x-hub-site-media) | Page의 이미지 자원을 관리합니다. 업로드한 이미지는 상대 경로를 반환하여 엔트리의 images 필드나 템플릿에서 참조할 수 있습니다.

jpeg/png/gif/webp만 허용됩니다(SVG는 XSS 위험으로 차단). |


### x hub site skill

사용 가능한 Skill 템플릿을 조회합니다. Skill는 특정 페이지 유형에 대한 AI 프롬프트(content),

페이지 스키마(pageSchema), 엔트리 스키마(entrySchema)를 정의합니다. 일반적인 Skill로 일기, 이력서, 포트폴리오 등이 있습니다.

Page을 만들기 전에 Skill를 선택해야 합니다.


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | 사용 가능한 모든 Skill 템플릿을 ID, 이름, 설명, 카테고리와 함께 나열하기 |
| [x hub site skill info](#x-hub-site-skill-info) | Skill의 세부 정보를 보며 다음을 반환합니다:
- content: 페이지 생성을 안내하는 AI 프롬프트
- schema: pageSchema(페이지 설정)와 entrySchema(required, systemFields, properties를 포함한 엔트리 필드 제약)를 포함
- exampleHtmlUrl: 스타일 참고용 예시 HTML URL |


### x hub site skill ls

사용 가능한 모든 Skill 템플릿을 ID, 이름, 설명, 카테고리와 함께 나열하기


- **예시**:

사용 가능한 모든 Skill 템플릿 나열하기

```sh
x hub site skill ls
```

모든 Skill 템플릿을 JSON 형식으로 나열하기

```sh
x hub site skill ls --json
```

- **사용법**:

```sh
x hub site skill ls
```

### x hub site skill info

Skill의 세부 정보를 보며 다음을 반환합니다:
- content: 페이지 생성을 안내하는 AI 프롬프트
- schema: pageSchema(페이지 설정)와 entrySchema(required, systemFields, properties를 포함한 엔트리 필드 제약)를 포함
- exampleHtmlUrl: 스타일 참고용 예시 HTML URL


- **예시**:

Skill &lt;skillId&gt;의 세부 정보 보기(AI 프롬프트 및 스키마 포함)

```sh
x hub site skill info <skillId>
```

- **사용법**:

```sh
x hub site skill info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Skill ID(skill ls에서) |


### x hub site create

AI가 생성한 HTML/ZIP 템플릿 파일을 업로드하고 공유 링크를 만들어 Page를 생성합니다.

먼저 `x hub site skill ls/info`로 Skill 템플릿을 선택해야 합니다.

성공하면 Page ID와 공유 URL을 반환합니다. 생성 후에는 `site entry add`로 데이터를 추가할 수 있습니다.


- **예시**:

Skill 템플릿을 사용해 Page를 만들고 템플릿 파일 업로드하기

```sh
x hub site create --skill <skillId> --title <title> <file>
```

templateSchema를 지정해 Page 만들기

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **사용법**:

```sh
x hub site create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 로컬 HTML 또는 ZIP 파일 경로. HTML은 직접 업로드하거나 여러 파일을 ZIP으로 묶어 업로드합니다(index.html 포함 필요). 최대 5MB. |


### x hub site ls

현재 사용자의 모든 Page를 ID, 제목, Skill, 공유 URL, 마지막 수정 시간과 함께 나열하기


- **예시**:

모든 사이트 나열하기

```sh
x hub site ls
```

모든 사이트를 JSON 형식으로 나열하기

```sh
x hub site ls --json
```

- **사용법**:

```sh
x hub site ls|list
```

### x hub site info

사이트 세부 정보를 보며 다음을 반환합니다:
- 기본 정보(ID, 제목, Skill, 공유 URL)
- templateSchema: 페이지 템플릿 설정(생성 시 설정한 경우에만 표시)
- entryCount: Page 내 엔트리 총수
- createdAt / updatedAt


- **예시**:

사이트 세부 정보 및 엔트리 수 보기

```sh
x hub site info <siteId>
```

- **사용법**:

```sh
x hub site info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID(`x hub site ls`에서) |


### x hub site rm

사이트를 삭제합니다. 소프트 삭제로 공유 링크가 즉시 무효화됩니다. 이 작업은 되돌릴 수 없습니다.


- **예시**:

사이트 &lt;siteId&gt; 삭제하기

```sh
x hub site rm <siteId>
```

- **사용법**:

```sh
x hub site rm|delete <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |


### x hub site template

Page의 템플릿 파일(HTML/CSS 등)을 관리합니다. 템플릿을 교체해도 기존 엔트리에는 영향을 주지 않습니다.


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Page의 템플릿 파일을 교체합니다(모든 엔트리 데이터 보존). 갱신된 templateSchema를 함께 보낼 수 있습니다.

FormData 필드명은 템플릿 파일명(index.html, style.css 등)이 됩니다. 경로 구분자는 사용할 수 없습니다. |


### x hub site template update

Page의 템플릿 파일을 교체합니다(모든 엔트리 데이터 보존). 갱신된 templateSchema를 함께 보낼 수 있습니다.

FormData 필드명은 템플릿 파일명(index.html, style.css 등)이 됩니다. 경로 구분자는 사용할 수 없습니다.


- **예시**:

사이트 템플릿 교체하기(엔트리 보존)

```sh
x hub site template update <siteId> <file>
```

템플릿을 교체하고 templateSchema 업데이트하기

```sh
x hub site template update --data <json> <siteId> <file>
```

- **사용법**:

```sh
x hub site template update <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |
| `#2` | 새 템플릿 HTML/ZIP 파일 경로(index.html 필수). 최대 5MB. |


### x hub site entry

Page의 엔트리(증분 데이터 레코드)를 관리합니다. 각 엔트리는 Skill의 entrySchema를 따르며,

Skill의 핵심 필드(text, mood, images 등)와 사용자 정의 필드를 포함하고, 시스템 필드 entryId/createdAt/updatedAt는 서버에서 생성됩니다.


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Page에 Entry를 추가합니다. 필드는 `--field key=value`로 전달하며(반복 가능),

필드는 Skill의 entrySchema를 따라야 합니다. |
| [x hub site entry ls](#x-hub-site-entry-ls) | Page의 모든 엔트리 나열하기(createdAt 기준 최신순) |
| [x hub site entry update](#x-hub-site-entry-update) | Entry를 부분적으로 업데이트합니다(기존 레코드에 병합됨). 시스템 필드(entryId/createdAt)는 덮어쓸 수 없으며 updatedAt이 자동 갱신됩니다. |
| [x hub site entry rm](#x-hub-site-entry-rm) | 엔트리 삭제하기 |


### x hub site entry add

Page에 Entry를 추가합니다. 필드는 `--field key=value`로 전달하며(반복 가능),

필드는 Skill의 entrySchema를 따라야 합니다.


- **예시**:

text=hello 엔트리 추가하기

```sh
x hub site entry add <siteId> --field text=hello
```

여러 필드를 가진 엔트리 추가하기

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **사용법**:

```sh
x hub site entry add|create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |


### x hub site entry ls

Page의 모든 엔트리 나열하기(createdAt 기준 최신순)


- **예시**:

사이트의 모든 엔트리 나열하기

```sh
x hub site entry ls <siteId>
```

엔트리를 JSON 형식으로 나열하기

```sh
x hub site entry ls --json <siteId>
```

- **사용법**:

```sh
x hub site entry ls|list <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |


### x hub site entry update

Entry를 부분적으로 업데이트합니다(기존 레코드에 병합됨). 시스템 필드(entryId/createdAt)는 덮어쓸 수 없으며 updatedAt이 자동 갱신됩니다.


- **예시**:

지정된 엔트리의 mood 필드 업데이트하기

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **사용법**:

```sh
x hub site entry update <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |
| `#2` | 엔트리 ID |


### x hub site entry rm

엔트리 삭제하기


- **예시**:

지정된 엔트리 삭제하기

```sh
x hub site entry rm <siteId> <entryId>
```

- **사용법**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |
| `#2` | 엔트리 ID |


### x hub site media

Page의 이미지 자원을 관리합니다. 업로드한 이미지는 상대 경로를 반환하여 엔트리의 images 필드나 템플릿에서 참조할 수 있습니다.

jpeg/png/gif/webp만 허용됩니다(SVG는 XSS 위험으로 차단).


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | 이미지를 Page에 업로드하고 imageId 및 상대 경로 반환하기 |


### x hub site media upload

이미지를 Page에 업로드하고 imageId 및 상대 경로 반환하기


- **예시**:

이미지를 업로드하고 상대 경로 가져오기

```sh
x hub site media upload <siteId> <image>
```

- **사용법**:

```sh
x hub site media upload|put <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사이트 ID |
| `#2` | 로컬 이미지 파일 경로(jpeg/png/gif/webp), 최대 5MB |
