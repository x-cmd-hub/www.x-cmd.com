---
url: /mod/ccal/cookbook-4.md
---

# Auspicious and Inauspicious Days

Folk customs regarding auspicious and inauspicious days can only be viewed as a social and cultural phenomenon, belonging to a form of mysticism that cannot be disproven. However, I believe they serve two purposes:

1.  **Alleviating Decision Fatigue**: When deciding where to eat lunch at the company, those of us with decision fatigue wrote a random number generator to determine the restaurant for the day. In my view, auspicious/inauspicious days can serve as a substitute for random numbers, helping people with decision fatigue allocate their decision-making energy to areas where it is truly needed.
2.  **Community Coordination**: For example, happy events and sad events should ideally not be held on the same day.

Of course, my primary motivation is curiosity! Curiosity is the biggest driving force behind this [ccal module](/mod/ccal.md) ~

## Currently Integrated Features of `x ccal`

```bash
x ccal              # Interactive view
x ccal i            # View today
x ccal i 2008-8-8   # View the opening day of the Beijing Olympics
x ccal i 2025-6-8   # View June 8, 2025. Note that this day is a San Niang Sha day.
```

## Common Taboos

### [San Niang Sha](https://baike.baidu.com/item/%E4%B8%89%E5%A8%98%E7%85%9E/3683402) (also mistakenly called San Yang Sha)

1.  Wedding ceremonies should avoid San Niang Sha days.
2.  Background Story: San Niang was an independent, modern-minded single woman who firmly refused to tolerate displays of affection. While protecting single people, she potentially created more single people.
3.  It is said that if a wedding takes place on a "San Niang Sha" day, the bride's auspicious energy will be overwhelming. Therefore, the bride should wear a red veil and be sheltered by a red umbrella during the wedding.

Folk tradition holds that the 3rd, 7th, 13th, 18th, 22nd, and 27th days of each lunar month are San Niang Sha days. However, in reality, the Heavenly Stems and Earthly Branches of the day must also be considered:

```markdown
The 3rd day coinciding with a Geng Wu day
The 7th day coinciding with a Xin Wei day
The 13th day coinciding with a Wu Shen day
The 18th day coinciding with a Ji You day
The 22nd day coinciding with a Bing Wu day
The 27th day coinciding with a Ding Wei day
```

Thus, the actual probability of occurrence is very low. Interestingly, in June 2025, the month when this module was completed, the 8th day is indeed a San Niang Sha day.

### Yang Gong Ji

On Yang Gong Ji days, it is advised not to hold weddings, undertake construction, visit relatives, travel far, or take long journeys.

There are thirteen Yang Gong Ji days throughout the year: the 13th of the 1st month, the 11th of the 2nd month, the 9th of the 3rd month, the 17th of the 4th month, the 15th of the 5th month, the 13th of the 6th month, the 11th of the 7th month, the 29th of the 7th month, the 27th of the 8th month, the 25th of the 9th month, the 23rd of the 10th month, the 21st of the 11th month, and the 19th of the 12th month.

This custom is currently prevalent in areas such as Shijiazhuang City and Lingshou County in Hebei Province, and among the Hakka people in Dongshan, Chengdu, Sichuan Province.

Reference: [Yang Gong Ji](https://baike.baidu.com/item/%E6%9D%A8%E5%85%AC%E5%BF%8C%E6%97%A5/3630656)

## Jian Chu Twelve Day Officers

The Jian Chu Twelve Day Officers are a traditional Chinese method for selecting auspicious dates. These twelve deities, named Jian, Chu, Man, Ping, Ding, Zhi, Po, Wei, Cheng, Shou, Kai, and Bi, take turns presiding over each day in a cycle. The presiding deity determines the auspiciousness or inauspiciousness of the day and the activities suitable for it.

The origin of the Twelve Day Officers is unclear, but it can be traced back to the late Warring States period. In the "Day Books" found in the Jiudian Chu Slips and Yunmeng Qin Slips, there are twelve deity names referred to as "Chu". Based on the regions where they circulated, they are divided into Qin Chu in the Qin state and Chu Chu in the Chu state. Both regions had twelve deity names, which were not entirely identical, suggesting a possible common origin. Because the calendars used by the Chu and Qin states differed, the starting month and day for calculating Jian Chu also differed, with a two-month difference between them, but both followed a twelve-day cycle. The Qin slip "Day Book" integrated both Chu Chu and Qin Chu.

The mnemonic rhyme for the auspiciousness of the twelve stars is: "Jian, Man, Ping, Shou are black; Chu, Wei, Ding, Zhi are yellow; Cheng and Kai are all usable; Po and Bi should not be encountered."

-   **Yellow Path Days (Auspicious Days)**: Chu, Wei, Ding, Zhi. Among these, Cheng and Kai days are particularly suitable for all matters.
-   **Black Path Days (Inauspicious Days)**: Jian, Man, Ping, Shou. Among these, Po and Bi days are unsuitable for all matters.

| Star | Explanation                                                                                                                               |
| :--- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| Jian | Refers to the beginning of something not yet completed. All matters can be undertaken, but construction should be avoided.                |
| Chu  | Refers to the meaning of clearing away. It is very auspicious for getting rid of the old and welcoming the new.                            |
| Man  | Refers to the meaning of completeness. Auspicious for sacrifices, but inauspicious for other matters. Most unsuitable for weddings.        |
| Ping | Refers to the meaning of smoothness. Both happy and sad events can be held.                                                               |
| Ding | Refers to everything being settled. Suitable for adoption, business, visits, exams, etc. Inauspicious for other unfortunate matters.      |
| Zhi  | Refers to being stubborn and inflexible in all matters. All happy and sad events should be avoided.                                       |
| Cheng | Refers to the accomplishment of all matters. Both happy and sad events can be undertaken.                                                 |
| Shou | Refers to the meaning of collecting or gathering. Only suitable for collecting, demanding, or burial. Inauspicious for other unfortunate matters. |
| Po   | Refers to the meaning of breaking or shattering. Avoid all happy and sad events. This day is referred to as the Xing Po day.              |
| Wei  | Refers to the meaning of being cautious in all matters. Matters can be undertaken but with caution; major matters should be treated as minor. |
| Kai  | Refers to being open and smooth, everything can be done.                                                                                  |
| Bi   | Refers to being blocked or closed. Suitable for collecting or burial, but unsuitable for other matters.                                   |

**References:**

-   [Wikipedia Jian Chu Twelve Deities](https://zh.wikipedia.org/wiki/%E5%BB%BA%E9%99%A4%E5%8D%81%E4%BA%8C%E7%A5%9E)
-   [Baidu Baike Twelve Day Officers](https://baike.baidu.com/item/%E5%8D%81%E4%BA%8C%E5%BB%BA%E6%98%9F/2146343)
-   [Twelve Day Officers](https://www.huaxia.com/c/2023/06/26/1718541.shtml)

## Rokuyō

Rokuyō first appeared in "Kong Ming Liu Yao Xing" (Zhuge Liang's Six Stars), while another theory attributes its creation to "Li Chunfeng" of the Tang Dynasty (one of the authors of the Tui Bei Tu).

In Japan, after entering the Meiji era, annotations predicting auspiciousness and inauspiciousness on calendars were considered superstition and prohibited by the government. Only "Rokuyō" was allowed to remain, which led to its rapid popularization among the Japanese public.

The current Japanese Rokuyō differs from the ancient Chinese version, and even differs from the Rokuyō before the late Edo period.

`x ccal` includes Japanese Rokuyō, partly out of curiosity and partly because these terms are used in daily life.

**Calculation Formula**: `(Lunar Month + Lunar Day) % 6`
A remainder of zero is Taian, a remainder of one is Shakku, and the sequence follows below.

The following content is based on [Japanese Wikipedia Rokuyō](https://ja.wikipedia.org/wiki/%E5%85%AD%E6%9B%9C)

### Taian: All Things Peaceful

Taian (たいあん) is considered a day suitable for all matters, meaning "great auspiciousness".

It is considered the most auspicious day among the Rokuyō, said to be lucky in all endeavors with no unsuccessful outcomes. "Taian" originates from "Tai An" (great peace), hence activities like weddings and Jōtō-shiki (ridgepole-raising ceremonies) are often chosen to be held on Taian days. Many people also choose this day for car registration, vehicle delivery, groundbreaking ceremonies for buildings, or property handover.

### Shakku: Quarrels --

-   Unsuitable for happy events, official business, lawsuits, or contracts. Only noon (11 AM to 1 PM, the Wu hour) is considered auspicious during the day; the rest of the time is inauspicious.
-   It is said that the Onmyōdō's Akajita day and Akaguchi day, or Taishaku (大赤), were combined and became one of the Rokuyō as an inauspicious day. Akajita day is considered the day presided over by the deity Akajita, who governs the western gate of Jupiter. Among the six subordinate Rakshasa deities guarding the gates, the third one is a threatening presence, so lawsuits and contracts should be avoided on this day. Additionally, Akaguchi day is considered the day presided over by the deity Akaguchi, who governs the eastern gate of Jupiter. Among the eight subordinate great demon deities, the fourth one, Happatsu-sotsu, is a presence that obstructs people's arguments, so lawsuits and contracts should also be avoided on this day. Akajita day has a 6-day cycle, and Akaguchi day has an 8-day cycle, so the cycles are different, but it is believed that these were summarized and incorporated into one of the Rokuyō, becoming "Shakku".
-   Because this day contains the character "赤" (red), caution should be exercised regarding fire and sharp objects. This means being mindful of things associated with "death" on this day.

**Difference from Chinese Chiku Day:**

-   The third day of the first lunar month each year (also called Chi Gou Ri). According to traditional Chinese customs, it is easy to have arguments and disputes with others on this day. To avoid inviting verbal conflict, people do not go out to visit relatives and friends, but stay at home to worship deities. Hence, Chi Kou Ri is also called "Xiao Nian Chao" (Minor New Year's Day).
-   [Wikipedia](https://zh.wikipedia.org/wiki/%E8%B5%A4%E5%8F%A3)

> **Li's Comment**: Suitable for staying home. It's best not even to play RPGs.

### Senshō: First Strike Wins

Senshō (せんしょう or せんかち in Japanese pronunciation) is a day suitable for completing tasks early, embodying the meaning of "first strike wins". It is said to be auspicious in the morning and inauspicious in the afternoon. This day is considered auspicious for handling urgent matters or engaging in lawsuits. In the past, it was also written as "Sokki" (速喜, quick joy) or "Sokichi" (即吉, immediate auspiciousness).

> **Li's Comment**: Don't be a 'wait-and-see' person; buy early and enjoy early.

### Tomobiki: Indecisive Outcome

-   Tomobiki (ともびき) is considered a day where the outcome is indecisive, neither good nor bad. Alternatively, when interpreted as "no win, no loss" or "attracting friends," it can be considered an auspicious day.
-   Tomobiki days are auspicious in the morning and evening, but inauspicious at noon.
-   It is believed that holding a funeral on a Tomobiki day will "pull friends to the underworld" (i.e., death). Therefore, funeral-related businesses and crematories may be closed on Tomobiki days. However, since Rokuyō is unrelated to Buddhism, some sects (such as Jōdo Shinshū) may hold funerals on Tomobiki days. Furthermore, an increasing number of local governments are abolishing the rule for crematories to close on Tomobiki days.
-   It is said that the superstition of avoiding funerals on Tomobiki days originally stemmed from confusion with "Tomobiki" (友曳), which is completely unrelated to Rokuyō. Tomobiki (友曳) is a custom referring to avoiding travel in the direction corresponding to the day's zodiac sign, or avoiding holding funerals on that day. Due to the identical pronunciation, it is believed that the two were confused.
-   Additionally, when dealing with celebratory events, some people interpret the aforementioned "no win, no loss" as "marital harmony" and thus choose this day for wedding ceremonies, or send wedding return gifts on this day to "share happiness."
-   Although the reading "ともびき" is common, its origin is the Chinese word "Liú Yǐn" (留引). Since it was read in Japanese and assigned the characters "ともびき" (友引), it is unrelated to "attracting friends." "Liú Yǐn" means that current matters continue or stagnate, and it is a "day to assess the situation and take action." If things are good, they continue; if they are bad, countermeasures should be taken.

### Senpu: First Mover Loses --

A day when urgent matters should be avoided. It is said that disputes and official business are also unfavorable, and it is best to remain calm in all matters. It means "the first to act will lose," corresponding to Senshō. It is said that on Senpu days, the morning is inauspicious and the afternoon is auspicious.

In the past, "Senpu" was sometimes written as "Shōkichi" (小吉, minor auspiciousness) or "Shūkichi" (周吉, surrounding auspiciousness), and was considered an auspicious day. The current interpretation arose from a forced interpretation of the characters.

> **Li's Comment**: No need to wake up early on this day; sleeping until noon can ward off disaster.

### Butsumetsu: All Merits Dissipate

Butsumetsu (ぶつめつ) is the most inauspicious day among the Rokuyō. Originally called "Kyomō" (虚亡), meaning no win or loss, it was later also called "Kūbō" (空亡). People interpreted it as everything being empty, so it was renamed "Butsumetsu" (物滅, things perish), and then transformed to mean the absence of Buddha's merits, thus using the character "佛" (Buddha). However, critics point out that historically, the notation "佛滅" first appeared in the "Banreki Ryōmen Kagami" compiled in Enkyō 4 (1747), and subsequent editions also used this notation, while the notation "物滅" first appeared in the "Ansei Zassho Banreki Taisei" (1854).

Butsumetsu day is considered unsuitable for all matters. It is the most inauspicious day in Rokuyō, and there is a custom of avoiding celebratory events such as weddings. Few people choose to hold weddings on this day. Therefore, some wedding venues offer discounts on Butsumetsu days. While other Rokuyō have multiple readings, Butsumetsu only has one reading, "ぶつめつ".

People often mistakenly interpret it literally as the day of Buddha's (Shakyamuni's) Nirvana (death). In the "Bunsei Ni U no Toshi Nenjū Kyōkun Uta Zen" from Bunsei 2 (1819), there is already an explanation for Butsumetsu: "It is said to be the anniversary of Buddha's death, unsuitable for all matters...". However, as mentioned above, Rokuyō did not originate from Buddhism and is unrelated to it. The day of Shakyamuni's death is considered to be February 15th, and it is merely a coincidence that the 15th of the second lunar month is always a Butsumetsu day.

Some also say: "On this day, one should be cautious in all matters, illness will be prolonged, but Buddhist services are permissible."

Furthermore, some interpret "物滅" (things perish) as "once things perish, new things begin," believing that this day is more suitable for starting new things than "Taian."
