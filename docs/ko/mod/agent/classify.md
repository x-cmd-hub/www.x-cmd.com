---
url: /ko/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

LLM으로 콘텐츠를 미리 정의된 카테고리로 분류합니다(--category로 후보 정의, 위치 인수 `-`는 stdin 읽기)


::: info classify는 LLM을 사용해 콘텐츠를 미리 정의된 카테고리로 자동 분류합니다.
--category &lt;name&gt; &lt;description&gt;으로 후보 카테고리를 정의합니다(여러 번 사용 가능).

분류할 콘텐츠는 인수로 전달합니다. 선두의 `-`(또는 `--pipe`, 콘텐츠 인수 앞에 위치)는 stdin/파이프에서 읽고,

인수도 함께 주어지면 stdin은 &lt;STDIN&gt; 블록으로 뒤에 추가됩니다.

콘텐츠도 `-`도 없으면 오류로 종료합니다.

출력은 두 부분으로 구성됩니다. 첫 줄은 카테고리 이름, 빈 줄 뒤에는 여러 줄의 markdown 이유가 이어집니다.

맞는 카테고리가 없으면 카테고리는 UNKNOWN이며, 이유에는 후보를 가능성 순서로 나열합니다.
:::


## 예시

예제: 사용자 피드백 분류

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

예제: `-`를 사용해 파이프 콘텐츠 분류

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## 사용법

```sh
x agent classify [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-`, `--pipe` | stdin/파이프에서 내용을 읽어 인수 내용 뒤에 &lt;STDIN&gt; 블록으로 추가합니다(콘텐츠 인수 앞에 있어야 함) |
| `--category` | 후보 카테고리 정의: --category &lt;name&gt; &lt;description&gt;(여러 번 사용 가능) |
