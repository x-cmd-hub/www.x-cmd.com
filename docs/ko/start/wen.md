---
url: /ko/start/wen.md
---

# X-CMD의 "Wen"(문)의 의미

**실용성에서 출발해 X에는 다음 다섯 가지 뜻이 담겨 있습니다:**

::::ul
:::li Expression
생각을 담는 그릇, 의지의 표현
:::
:::li Execution
실행
:::
:::li Extension
인간의 의지를 확장하는 것
:::
:::li Exploration
호기심과 탐구, 문명 발전의 핵심 추진력
:::
:::li Cross
여러 강력한 도구가 만들어 내는 곱셈 효과
:::
::::

**뜻에서 출발해 - 사람과 X:**

사람과 X는 `文`(문) 글자를 이룹니다. x-cmd 팀의 토템이기도 합니다. X는 도구이고 사람은 주체입니다.

<div class="grid grid-cols-4 gap-x-4">
    <div class="flex items-end justify-center"><img src="/image/start/taowen.webp" alt="Zhu Shu Tao Wen" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/dazhuan.webp" alt="Da Zhuan" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/xiaozhuan.webp" alt="Xiao Zhuan" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/kaishu.webp" alt="Kai Shu" /></div>
   <div class="text-center border rd mt-4 py-2 text-sm">Zhū Shū Táo Wén<br> (주서도문)</div>
   <div class="text-center border rd mt-4 py-2 text-sm">Dà Zhuàn<br> (대전)</div>
   <div class="text-center border rd mt-4 py-2 text-sm">Xiǎo Zhuàn<br> (소전)</div>
   <div class="text-center border rd mt-4 py-2 text-sm">Kǎi Shū<br> (개서)</div>
</div>

## X와 "Wen" 토템

2019년에 TypeScript와 JavaScript를 어디서나 실행할 수 있는 TypeShell을 만들었습니다([upx](/ko/pkg/upx.md)로 압축한 15MB 단일 실행 파일). 그런데 곧바로 [npx](/ko/mod/npx.md)와 [deno](/ko/pkg/deno.md)를 발견했습니다. 이 두 도구를 보니 목표를 어떤 코드든 실행할 수 있는 수준으로 끌어올려야 한다는 걸 깨달았습니다 — Execute Any script... 그래서 `x`가 명령어가 되었습니다.

이 과정에서 TypeScript, Golang, C, Bash로 구현을 시도해 보고, 마침내 익숙하지 않은 Shell + AWK를 최종 구현 방식으로 채택했습니다. 3년간의 노력 끝에 x-cmd는 드디어 형태를 갖추었고 실용적이 되었습니다. 이 과정에서 `x`와 `文`는 점차 우리 팀의 "부족 토템"(wén)이 되었습니다.

x-cmd의 능력과 조합하면, "부족의 사제"로서 저는 `x` 토템에 대해 독특한 해석을 가지고 있습니다.

### 토르의 망치, 구름, 번개

::::ol
:::li 강력한 실행 도구
x-cmd를 바탕으로 바이너리나 스크립트를 받아 원하는 기능을 구현할 수 있습니다 -- 마치 토르의 망치처럼.
:::

:::li 클라우드 컴퓨팅이 주는 로컬 능력의 확장
x-cmd의 목표는 네트워크를 이용해 클라우드 능력을 터미널 안으로 끌어오는 것입니다.
:::

:::li CROSS와 곱셈 효과
개발을 하며 여러 클라우드 CLI와 로컬 명령어 도구를 조합하면 엄청난 곱셈 효과가 납니다. 이는 Unix 설계 철학 -- 텍스트를 연결 매체로 삼는(zàitǐ) 작고 아름다운 도구 조합으로 문제를 푸는 — 에도 맞습니다.
:::

:::li 구름에서 태어난 번개
토르의 망치에서 가장 강한 힘은 `cloud`에서 태어난 번개에서 나옵니다. 이 이미지는 x-cmd를 매개로 삼아 로컬과 클라우드 능력을 통합하는 사람에게 엄청난 결합력이 생긴다는 그림(àn hé)과도 닿아 있습니다.
:::
::::

### 주서문자와 "Wen" 토템

::::ol
:::li 고고학적 발견
프로그래밍 언어와 인간 언어, 문자에 대해 계속 생각하던 중에 흥미로운 고고학적 발견을 마주했습니다. [주서문자(Zhu Shu Wen Zi)](https://zh.wikipedia.org/wiki/%E6%9C%B1%E4%B9%A6%E6%96%87%E5%AD%97).
:::

:::li 4000년의 유산
주서문자는 성숙한 문자체는 아니지만, 4000년이 지난 뒤에도 토기 문양에 나타난 `文` 부호는 후손들에게 너무나 익숙해 보입니다.
:::

:::li 문명의 시작점
흥미롭게도 이 `文` 부호는 현재 중국 고고학에서 판별할 수 있는 가장 오래된 문자입니다. 문자의 등장은 인간의 추상적 사고 능력과 문명에서 이정표인 사건으로 문명의 시작을 알립니다. `Wénzì` 같은 단어를 볼 때 그 안의 `wen`(`文`)이 무한한 감정(gǎnkǎi)을 불러일으킵니다.
:::

:::li 위에 사람, 아래에 X
주서의 `文` 글자를 자세히 보면 위에 `人`(사람)이 있고 아래에는 `乂`가 있습니다:

- **위에 사람, 더는 위에 천문 현상이 아니라**: 패턴을 발견하고 다루려는 사람들
- **`乂`에 대해**: 이 한 글자는 잡초를 뽑는 것(농업 문명)으로 이해할 수 있고, 확장하면 통치한다는 뜻으로도 쓰입니다. 다만 Wen의 형태만 보면 《수우전자》에 따르면 이는 '부호'를 가리킵니다. 사실 이는 매우 생생한 이미지입니다. `乂`는 거북이 등껍질의 균열과 아주 닮았고, 바구아 육야의 `yao`도 여기서 갈라져 나왔습니다
- **부호로 삼고, 양식 만들고, 이름 붙이고, 다스리기**: 속기는 결국 끝나고 패턴은 계속 반복됩니다. 이성의 빛이 처음 드러나고(chū xiàn) 인간 문명이 시작됩니다
:::

:::li 토템의 두 차원
제가 취하는 이미지는 사람과 X로, 이 토템의 두 차원을 이룹니다.
:::

:::li 생각의 그릇
`文`은 소통일 뿐 아니라 생각의 그릇이기도 합니다. 문자로 직렬화되는 것은 문명(wénmíng)이며, 앞으로 세대의 머릿속에 설치되는 운영체제입니다.
:::

:::li 토기 문양의 또 다른 글자
흥미롭게도 토기 문양의 두 글자를 어떤 이는 문요로, 다른 이는 문명이나 문령으로 읽습니다.

- 야오(yao)가 문덕으로 세상을 다스린다는 것은 한 유학자들의 아름다운 전설입니다. [죽서기](https://zh.wikipedia.org/wiki/%E7%AB%B9%E6%9B%B8%E7%B4%80%E5B9%B4)는 반드시 완전히 사실은 아니더라도 인간의 본성에 더 맞닿은 무언가를 서술합니다. [타오시 평저에 "문령"이 새겨진 까닭](https://www.cssn.cn/kgxc/kgxc_kgsb/202308/t20230803_5676783.shtml)
- 또 다른 해석은 문의입니다. 의라는 글자는 상상할 여지가 많아 매우 흥미롭습니다. 이것도 우리 조상이 남겨준 로맨스입니다
:::
::::

### 사람 x AI

::::ul
:::li 인간 사고의 수렴
인간의 사고가 수렴하는 순간은 언제나 사람들을 움직입니다. 다만 우리가 점점 더 목격하게 되는 것은, 사고를 주고받는 상대가 더 자주 LLM/AI라는 사실입니다.
:::
:::li 인간 문명의 다음 단계
이것이 인간 문명의 다음 단계입니다. 사람 x AI.
:::
::::

## 마지막으로

바람과 구름이 변하는 세계에서 인류가 파도를 깨고 미지의 세계로 나아가는 일은 문명 발전의 지속적 추진력입니다. 이것이 바로 `People`와 `x`의 이야기입니다. 이 x는 평범하고 밋밋할 수도 있고, 화려하고 다채로울 수도 있습니다. 어느 쪽이든 당신이 정할 일입니다.

## 참고 자료

- [문 부수](https://zh.wikipedia.org/wiki/%E6%96%87%E9%83%A8)
- [주서문자(Zhu Shu Wen Zi)](https://zh.wikipedia.org/wiki/%E6%9C%B1%E4%B9%A6%E6%96%87%E5%AD%97)
- [타오시 평저에 "문령"이 새겨진 까닭](https://www.cssn.cn/kgxc/kgxc_kgsb/202308/t20230803_5676783.shtml)
