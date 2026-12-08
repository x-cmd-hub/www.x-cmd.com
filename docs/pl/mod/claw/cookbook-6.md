---
url: /pl/mod/claw/cookbook-6.md
---

# Zautomatyzowany publiczny profil WeChat: AI zajmuje się researchem tematów i publikowaniem, oszczędzając 2 godziny dziennie

Dla twórcy publicznego profilu na WeChat, który publikuje codziennie, korzystanie z AI oznacza przeglądanie X, Reddit, GitHub, Weibo, Zhihu, Xiaohongshu i Bilibili kilka razy dziennie, aby wyłuskać wartościowe trendy i przemyśleć kąty oraz tytuły. Proces ten zajmował dawniej 2-3 godziny, zjadając czas przeznaczony na właściwe projekty i eksplorację produktu.

## Zautomatyzowany potok treści

Dzięki x claw możesz zbudować **zautomatyzowany potok treści**. Na przykład utwórz trzy boty w Feishu i dodaj je do tej samej grupy, każdy z własnym workspace:

::::ul
:::li Bot tematyczny (1 Agent, 3 Skills)
Pierwsze AI zbiera najnowsze trendy z X, Reddit i GitHub, filtrując je według słów kluczowych tematu (AI, nowa energia, konsumpcja itd.)

- **Info Crawl Skill**: zbieranie najnowszych trendów z X, Reddit i GitHub
- **Topic Filter Skill**: generowanie TOP10 tematów wartych obserwowania, z opisem zdarzenia, głównym kątem i proponowanym tytułem
- **Quality Audit Skill**: stosowanie stałej metodologii do oceny tematów i odsiewania kątów nieoryginalnych lub nieaktualnych

:::li Bot generujący artykuły
Drugie AI pełni rolę „redaktora", generując kompletne szkice artykułów na podstawie listy tematów i stylu pisania

:::li Bot publikujący
Trzecie AI korzysta z Agent Browser, aby automatycznie zalogować się na platformę publicznego profilu WeChat i opublikować wygenerowane artykuły jako szkice
:::
:::

Ostatecznym wynikiem są **artykuły na publiczny profil WeChat gotowe do publikacji**.

:::
::::

## Podstawowa konfiguracja

x claw obsługuje wiele platform IM. Podstawową konfigurację znajdziesz w [Feishu AI Agent](/pl/mod/claw/2-cn.md).
