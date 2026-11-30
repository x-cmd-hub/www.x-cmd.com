---
url: /mod/ccal/cookbook-2.md
---

# About Weekdays

`x ccal` supports various weekday naming conventions, aiming to accommodate different users' habits. (From the author's perspective, implementing these was purely for fun~)

As early as the pre-Qin period, China already adopted a seven-day cycle, distinguishing these seven days by the seven celestial bodies (the Seven Luminaries: Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn). This tradition is still preserved in Japan and Korea today, using the names Sun, Moon, Fire, Water, Wood, Gold, Earth. In ancient times, the order of these celestial bodies might have differed, but they all shared the characteristic of placing the Sun first.

During the late Qing and early Republic periods, Chinese people gradually adopted "星期" (xingqi, literally meaning planet and cycle, indicating its origin) combined with numbers, or "礼拜" (libai) as names. However, no matter how simplified, the seventh day is never called "星期七" or "礼拜七", but rather "星期日/天" (Sunday/Heaven) or "礼拜日" (Sunday). If computers had been invented 50 years earlier, there might have been terms like "星期零" or "礼拜零" (0 resembles the character for Sun/Day, which is quite philosophical).

Chinese also has the term "周" (zhou), which in this context, the concept of celestial bodies has faded, emphasizing more the nature of the cycle.

In `x ccal`, you can freely set different weekday names:

```bash
x ccal --cfg wdtitle=yao     # Uses the Seven Luminaries names still preserved in Japan and Korea
x ccal --cfg wdtitle=xingqi  # Uses 星期日...星期六 (Sunday...Saturday)
x ccal --cfg wdtitle=zhou    # Uses 周日...周六 (Sunday...Saturday)
x ccal --cfg wdtitle=libai   # Uses 礼拜日...礼拜六 (Sunday...Saturday)

x ccal init # Modify the wdtitle attribute in the interactive interface
```

![ccal_cfg](/image/mod/ccal.1_6.webp)

[Reference](https://zh-classical.wikipedia.org/wiki/%E6%98%9F%E6%9C%9F)

## The First Day of the Week

As a programmer, I personally prefer the scheme starting with `Day (0)`, so [`x ccal`](/mod/ccal.md) defaults to Sunday as the first day of the week. Of course, users can adjust this according to their needs.

Different organizations and cultures have different considerations for this. For example, in the ISO 8601 date and time standard, the first day of the [standard week](https://en.wikipedia.org/wiki/ISO_8601#Week_dates) is Monday.

Therefore, we provide flexible configuration options:

```bash
x ccal --cfg wdstart=0    # Starts on Sunday, default
x ccal --cfg wdstart=1    # Starts on Monday
x ccal --cfg wdstart=2    # Starts on Tuesday

x ccal init # Modify the start attribute in the interactive interface
```

This concludes the technical introduction and design philosophy regarding weekdays and dates in [`x ccal`](/mod/ccal.md).

## Digression: Ten-Day Cycle, From Sun Worship to Shooting the Suns

As mentioned above, the weekly cycle always places the Sun first. From a modern astronomical perspective, this is because we are in the solar system, centered around the Sun. But a deeper reason is rooted in humanity's ancient sun worship.

In fact, besides the seven-day cycle, there is also the ancient custom of a ten-day cycle. This custom is still preserved today, for example, we often divide a month into three "旬" (xun), with ten days (or approximately ten days) constituting one "旬". If you look at the structure of the character "旬", it also contains "日" (sun/day). Tracing back to oracle bone script, it is a cross (十字) plus a cyclical arc shape (日), perfectly illustrating the concept of a cycle.

The most famous and interesting story of the ten-day cycle is arguably Hou Yi shooting the suns. I first heard this story at the age of 7 ("Five Thousand Years of Culture"). The story goes that the Heavenly Emperor had ten sun sons, originally each sun was on duty for one day (perhaps the origin of the term "值日", meaning 'on duty for the day'), while the other nine rested on a tree (perhaps similar to the World Tree in the Norse Odin system). But one day, all ten suns suddenly jumped into the sky to play, and the weather immediately became scorching hot and dry, causing a great catastrophe for humanity. Humans were helpless (for ancient agricultural societies, this was undoubtedly a fatal blow, hence records of witches exposing themselves to the sun to pray for rain; this kind of sacrifice ritual left a deep impression on me, frankly speaking, the book "Classic of Mountains and Seas" is somewhat unsuitable for children).

At this point, a celestial being named Hou Yi stepped forward, holding a divine bow, and shot down the suns one by one. Perhaps because he was shooting too enthusiastically, fortunately someone reminded him, so one sun was left in the end. From then on, the surviving sun obediently went to work, changing from `on duty one day, rest nine` to `no rest all year`.

The Heavenly Emperor was thus enraged, and as punishment, demoted Hou Yi and his wife Chang'e to mortals, denying them eternal life. Chang'e, seeking eternal life, overdosed on medicine and fled to the moon. Hou Yi was later betrayed by his apprentice and died from a hidden arrow. (Perhaps this story wants to tell us that behind success... there are always hidden dangers?)

Later, when I read about the history of the Xia and Shang dynasties, specifically Taikang losing his state and Shaokang's restoration, I learned that Hou Yi was actually "后" (Hou, meaning leader) Yi (his name), and as the leader of the Youqiong clan, he expelled Taikang and overthrew the Xia regime. This is the historical "shooting the suns". And later, reading about Hou Yi being murdered and usurped by his subordinate Han Zhuo, I immediately thought of the apprentice who injured him with a hidden arrow in the myth.

Even later, reading about King Wu Yi of Shang shooting the sky, and the reforms in the late Shang period such as gradually simplifying sacrificial rites, appointing minor officials, adopting primogeniture, marginalizing nobles and priests, and monopolizing oracle bone divination to further centralize power, I could vaguely see the shadow of the "ten suns worship gradually evolving into one sun in the sky" within them.

## Materialized Artifacts: The Bronze Sacred Tree of Sanxingdui

Specifically regarding archaeological artifacts, the Bronze Sacred Tree of Sanxingdui must be mentioned. Thanks to the archaeologists' nearly ten years of restoration efforts, we can once again see how the concepts of the ten-day worship and being on duty were materialized in ancient times – our generation has seen many ancient objects that even Sima Qian never saw.

Furthermore, Sanxingdui is not an alien civilization, nor is it ancient Egyptian civilization. The "Eastern Origin of Sanxingdui" theory is supported by relatively sufficient archaeological evidence. From an archaeological perspective, this also seems related to the Yellow Emperor tribe's conquest of Sanwei (San Miao, Chi You). I will add relevant materials later.

The sacred tree in the image above only has nine suns; the "center position" at the top of the tree is empty – Sanxingdui has multiple burial pits, and a host of divine artifacts were deliberately damaged and buried (as a form of suppression). Perhaps they can never be fully restored – or perhaps, the tenth sun is in the sky. (This is like some seven-story pagodas only having five stories, one in the sky, one on the ground, primarily relying on abstract imagination and sublimation~)
