---
url: /ko/mod/hua/cookbook-1.md
---

# x hua - 주머니 속 중국 고전 도서관

디지털 시대에 중국 고전 문학의 보물을 어떻게 편리하게 감상할 수 있을까요? `x hua` 명령어는 고대의 지혜와 시적 아름다움의 세계로 통하는 문을 열어 줍니다. 단순한 명령어를 넘어, 휴대 가능한 독서실 같은 것으로 터미널 안에서 *Classic of Poetry*, *Chu Ci*, *Three Hundred Tang Poems* 같은 시대를 건너고 남은 고전을 편하게 둘러볼 수 있게 해 줍니다. 중국 문화와 명령줄을 모두 좋아하는 사람이라면 꼭 해 볼 만한 도구입니다.

::: tip
`x hua`를 바로 실행하면 고전 선택 화면으로 들어갑니다
:::

## 원클릭 시작: 중국 문화 고전 총람

`x hua`를 처음 만났다면 가장 직관적인 방법은 파라미터 없이 실행하는 것입니다:

```sh
x hua
```

![hua_1](/ko/image/mod/hua_1.webp)

실행하면 깔끔한 텍스트 선택 화면이 열리며, 널리 알려진 고전 제목이 나열됩니다:

* `sj`: *Classic of Poetry* (shījīng)
* `cc`: *Chu Ci* (chǔcí)
* `ts`: *Three Hundred Tang Poems* (tángshī sānbǎi shǒu)
* `sc`: *Three Hundred Song Words* (sòngcí sānbǎi shǒu)
* `qjs`: *Poems of a Thousand Families* (qiānjiā shī)
* `dx`: *Da Xue* (dàxué)
* `zy`: *Doctrine of the Mean* (zhōngyōng)
* `ly`: *The Analects* (lúnyǔ)
* `mz`: *Mencius* (mèngzǐ)
* `gwgz`: *Guwen Guanzhi* (gǔwén guānzhǐ)
* `caocao`: *Cao Cao's Poems* (cáocāo shījí)

위아래 방향키로 목록을 오갈 수 있고, Enter 키를 누르면 해당 고전의 읽기 화면으로 들어갑니다.

*The Analects* 같은 관심 있는 고전을 고른 뒤 Enter 키를 누르세요. 그러면 강력한 인터랙티브 선택 화면으로 들어갑니다. `fzf`가 통합되어 있어 빠른 모호 검색을 할 수 있습니다.
이 화면에서는:

::::ul
:::li 왼쪽 영역
고전의 편 목록을 보여 줍니다. 저자 "Li Bai"나 제목 "Quiet Night Thoughts" 같은 키워드를 직접 입력해 목록을 실시간으로 걸러낼 수 있습니다
:::

:::li 오른쪽 영역
현재 커서가 가리키는 편 내용의 미리보기를 동기화해 표시합니다. 고를 전에 빠르게 훑어볼 수 있어 검색 효율이 크게 떨어오지 않습니다
:::
::::

![hua_2](/ko/image/mod/hua_2.webp)

원하는 편을 찾으면 다시 Enter 키를 눌러 확인합니다.
그 편의 전문이 터미널 화면에 완전히 또렷하게 출력되어 한 폭 읽을 수 있습니다. 고전을 고르는 것부터 전문을 읽는 것까지 전체 과정이 매끄럽고 끊김 없이 이어집니다.

![hua_3](/ko/image/mod/hua_3.webp)

## 시의 바다: 당시 삼백 수 살펴보기

당시 시에 특별한 애착이 있고 *Three Hundred Tang Poems*에 바로 들어가고 싶다면, `x hua`가 편리한 길을 제공합니다. 다음을 입력하면 됩니다:

```sh
x hua ts
```

![hua_4](/ko/image/mod/hua_4.webp)

::: tip
여기서 `ts`는 `tangshi300`(Three Hundred Tang Poems)의 약자입니다
:::

명령을 실행하면 메인 메뉴를 건너뛰고 *Three Hundred Tang Poems* 전용의 편 선택 화면으로 바로 들어갑니다.

시 제목, 저자 이름, 시 구절 일부 같은 키워드를 직접 입력해 모호 검색을 할 수 있고, `fzf`가 일치하는 결과를 실시간으로 걸러냅니다. 오른쪽에는 보통 현재 선택한 시의 전체 내용을 실시간으로 보여 주는 미리보기 창이 있습니다. 원하는 시를 찾으면 Enter 키를 눌러 터미널에서 시를 온전히 읽으세요.

## 소리의 운율: 송어 삼백 수의 풍경

당시 시를 조회하는 것과 비슷하게, 송어의 우아함과 대담함을 음미하고 싶다면 다음 명령을 쓰세요:

```sh
x hua sc
```

![hua_5](/ko/image/mod/hua_5.webp)

`sc`는 `songci300`(Three Hundred Song Words)의 약자입니다. 마찬가지로 `fzf`로 움직이는 인터랙티브 화면이 열려 *Three Hundred Song Words* 작품을 효율적으로 둘러보고 검색할 수 있습니다.

화면 구성과 조작 방식은 *Three Hundred Tang Poems* 조회 화면과 대체로 같습니다. 곡조, 저자, 내용 미리보기 같은 정보를 모두 담고 있습니다. 키워드로 Su Shi의 "The Great River Flows East"나 Li Qingzhao의 "Seeking, Seeking"을 빠르게 찾아낼 수 있습니다.

## 고급 팁: 읽기 경험을 유연하게 조절하기

`fzf` 인터랙티브 화면을 쓸 때(당시·송 시를 읽을 때 등) `x hua`는 읽기 경험을 최적화하는 아주 유용한 팁도 함께 제공합니다:

::::ul
:::li `Ctrl-r`: 미리보기 창 레이아웃 전환
이 단축키로 미리보기 모드를 바꿀 수 있습니다. 미리보기 창을 오른쪽에서 아래로 옮기거나, 목록에 집중할 수 있도록 미리보기 창을 잠시 감추는 것도 가능합니다. 터미널 창 크기나 개인 취향에 따라 유용하게 쓸 수 있습니다
:::
::::

![hua_6](/ko/image/mod/hua_6.webp)

`x hua`는 깊은 중국 고전을 작은 명령줄 한 줄로 응축했습니다. 현대적인 CLI 도구의 편리함 덕분에 고전 읽기와 찾기가 그 어느 때보다 효율적이고 즐거워졌습니다. 구절을 빠르게 찾아볼지, 고전을 체계적으로 음미할지, `x hua`는 훌륭한 문화 도우미가 됩니다. 지금 바로 명령줄 문화 여행을 시작해 보세요!
