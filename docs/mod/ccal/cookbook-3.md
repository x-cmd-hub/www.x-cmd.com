---
url: /mod/ccal/cookbook-3.md
---

# Chronology Systems

## Our Country Adopts the Gregorian Calendar

The Gregorian calendar, known as the Western calendar during the Qing Dynasty, is the standard calendar used in China. After the establishment of the Republic of China, Mr. Sun Yat-sen, upon assuming the provisional presidency, immediately issued the "Order to Adopt the Solar Calendar".

On September 27, 1949, the First Plenary Session of the Chinese People's Political Consultative Conference decided that the People's Republic of China would adopt the universally used Common Era (AD) chronology system.

> **AD One == Yuanshi One**: Emperor Ping of Han, Liu Kan, ascended the throne in the year before Common Era One (BC 1). Due to his youth, Wang Mang held power and changed the era name to [`Yuanshi`](https://baike.baidu.com/item/%E5%85%83%E5%A7%8B/3167180) the following year (i.e., Common Era One). Therefore, the `Yuanshi First Year` of Emperor Ping of Han is `Common Era One`. This adds another piece of evidence to the argument that [Wang Mang was a time traveler](https://www.bing.com/search?q=王莽是个穿越者).

## No Year Zero in AD and Numerical Representation of BC Years

The Common Era chronology system designates the year of Jesus' birth as the first year, i.e., Common Era One (AD 1). The year before Common Era One (BC 1) is the year before the first year, not Common Era Zero.
Therefore, the year following BC 1 is AD 1.

For ease of calculation, for years before the Common Era, a negative sign is used, and the numerical value is increased by one:

| Event                                     | Numerical Representation | Common Era Chronology |
| :---------------------------------------- | :----------------------- | :-------------------- |
| Article Written                           | 2025                     | AD 2025               |
| Birth of Jesus, Emperor Ping of Han Changes Era (Yuanshi Year 1) | 1                        | AD 1                  |
| Qin Shi Huang Destroys Qi, Unifies China  | -220                     | BC 221                |
| Battle of Muye, King Wu Conquers Yin      | -1045                    | BC 1046               |

This also **gives rise** to a question – does the 21st century begin in 2000 or 2001?

Official documents generally recognize 2001 as the first year of the 21st century, and 2000 as the last year of the **20th** century. For example, the [New Year's Address for 2001: Jointly Create a Beautiful New Century](https://www.gov.cn/gongbao/content/2001/content_61231.htm) mentions "extending congratulations for the first New Year of the new century".

## Xuanyuan (Yellow Emperor) Chronology, Daoist Calendar

1.  Uses the traditional Chinese lunar calendar, not the Gregorian calendar.
2.  According to Daoist teachings, the Yellow Emperor began his reign at the age of 20, which corresponds to BC 2697.
3.  Therefore, the formula is `(Lunar Calendar) Year + 2697 Years`.

-   [Baidu Baike on "Yellow Emperor Chronology"](https://baike.baidu.com/item/%E9%BB%84%E5%B8%9D%E7%BA%AA%E5%B9%B4/3152927)
-   [CPPCC Proposal: Proposal on Establishing the Xuanyuan Chronology (XY)](https://ihistory.ifeng.com/mip/43334638/news.shtml)

Disagreements:

1.  The calculation process is not necessarily widely accepted. The era is distant, and historical texts may contain errors or forgeries, lacking archaeological support, making it difficult to unify.
2.  Mr. Sun Yat-sen's "Order to Adopt the Solar Calendar" also introduced the Yellow Emperor Chronology as a reference. The "Circular on Calendar and Era Change" stipulated: "The Republic of China shall adopt the solar calendar, with the 4609th year of the Yellow Emperor's era, which is the 13th day of the 11th month of the Xinhai year, as the first day of the first year of the Republic of China."
3.  The widely used Yellow Emperor calendar is based on the lunar calendar, but the aforementioned CPPCC proposal, to be compatible with the Gregorian calendar, directly uses `(Gregorian Calendar) Year + 2697`.

Current Approach:

1.  I believe that, like the Heavenly Stems and Earthly Branches, the Yellow Emperor calendar is more about paying tribute to traditional culture.
2.  Since the Gregorian calendar is widely used, changing the era would incur costs. Therefore, the role of the Yellow Emperor chronology is not for practical use but for tribute.
3.  Given this, it should be carried through consistently, using the traditional Chinese lunar calendar as the basis for the Yellow Emperor chronology. The current implementation of [`x ccal`](/mod/ccal.md) **calculates the Yellow Emperor chronology based on the lunar calendar**.

We have adopted the more concise term `Xuanyuan xxxx Year`:

1.  `(The Yellow Emperor) received the state at Youxiong, resided at Xuanyuan Hill, hence taking it as his name and also his appellation.`
2.  Refer to [Wikipedia](https://zh.wikipedia.org/wiki/%E9%BB%84%E5%B8%9D) for reference.
3.  Legend has it he was born on the third day of the third lunar month; a common saying is "Second day of the second month, the dragon raises its head; third day of the third month, Xuanyuan is born."

## Buddhist Calendar

1.  The year of the Buddha's (Shakyamuni's) Nirvana is the first year of the Buddhist calendar - BC 543.
2.  Disagreements arise regarding whether to use the Gregorian or lunar calendar year. Note that different countries' time zones may lead to differences in the date of the full moon.
3.  The specific date of the Buddha's Nirvana (Vesak Day) varies among different Buddhist traditions. For example, Theravada Buddhist regions (such as Thailand, Sri Lanka, etc., and parts of Yunnan, China) usually set it on the fifteenth day of the fourth lunar month (the full moon day of the fourth month), while Japan designates it as April 8th of the Gregorian calendar.

Since [`x ccal`](/mod/ccal.md) is primarily for Chinese users, its implementation uses the year of the Buddha's Nirvana (BC 543) as the first year of the Buddhist calendar. Regarding the specific date of the Buddha's Nirvana (Vesak Day), the date differs in different traditions; for example, Theravada Buddhist regions usually set it on the fifteenth day of the fourth lunar month.

**First Buddhist Conference:**

-   [Conference Website](https://wfbhq.org/general-conference-detail.php?id=015000018)
-   [Conference Communiqué](https://wfbhq.org/uploads/conferences/015000018/01505/Resolution-1st.pdf)
-   [Conference Proceedings](https://wfbhq.org//uploads/conferences/015000018/01507/Record-of-Proceedings-1st.pdf)

> Quote: The Conference also pledged to the government of countries where Buddhist communities are to be found to recognize the first full moon day of May as Buddha Day or Vesak Day.

This quote refers to a resolution from the First Conference of the World Fellowship of Buddhists regarding the date of Vesak Day, suggesting that the first full moon day of May in the Gregorian calendar be recognized as Vesak Day; this is the day of Nirvana, which is the first day of the first year of the Buddhist calendar.

**Popular Science Article Referenced in This Article:**

[By what calendar is "Buddha's Birthday" celebrated?](https://www.163.com/dy/article/F6AG8O7L05239F82.html)
