---
url: /de/start/support-us.md
---

<h1 class="visually-hidden">Unterstütze uns</h1>

# Bitte unterstütze uns

## Über uns

Das Entwicklungsteam von X-CMD wurde 2021 gegründet und widmet sich seitdem der Entwicklung von X-CMD und dem Aufbau des Ökosystems rund um X-CMD. Wir sind eine Gruppe von Entwicklern, die Technik lieben, und wollen ein wirklich nützliches Werkzeug schaffen, das jedem hilft, effizienter zu arbeiten.

Wir haben uns für POSIX-SHELL entschieden, nicht weil wir andere Sprachen (wie Rust, Go, Python, TypeScript, C) nicht verstehen – ganz im Gegenteil: Die Vorgänger von X-CMD haben diese Lösungen seit 2018 ausprobiert. Ich plane außerdem, nach und nach Features aus anderen Sprachen an den passenden Stellen und in den passenden Szenarien von X-CMD zu übernehmen, um Funktionalität und Performance zu verbessern.

Die endgültige Wahl von POSIX-SHELL war eine sorgfältig abgewogene Abwägung: POSIX-SHELL ist in sehr vielen Laufzeitumgebungen verfügbar, startet extrem schnell, hat transparenten Code und bringt in Szenarien, in denen I/O viel Zeit kostet, insgesamt klare Vorteile mit sich.

### Der Weg unserer Technologieauswahl

::::ul
:::li 2018~2019
`TypeScript` (ähnlich wie npx)
:::
:::li 2020
`Golang` (für die Startgeschwindigkeit)
:::
:::li 2020
`C/Rust` (für die Größe und die Startgeschwindigkeit)
:::
:::li 2021
`Bash` (Zusammenführung des x-bash-Projekts)
:::
:::li ~ Heute
`POSIX-SHELL` (die Grenzen von POSIX-SHELL bei Performance und Funktionsumfang werden ausgereizt; erst nach mehreren Neuschreibungen und Vergleichen festgelegt)
:::
::::

## Jetzt handeln und die Entwicklung von x-cmd unterstützen

Deine Unterstützung ist für uns entscheidend, weil sie uns hilft, mehr Zeit in die Verbesserung von X-CMD und in ein besseres Produkt zu investieren.

::::ul
:::li Nutzer-Austauschgruppen beitreten
Tritt unseren [Nutzer-Austauschgruppen](/de/start/community.md) bei, um Nutzungserfahrungen und Vorschläge mit Entwicklern und Nutzern auszutauschen. Dein Feedback ist für uns sehr wertvoll.
:::

:::li Feedback einreichen
Reiche die Probleme oder Vorschläge, die dir begegnen, in den [Discussions](https://github.com/x-cmd/x-cmd/discussions) und [Issues](https://github.com/x-cmd/x-cmd/issues) ein.
:::

:::li Lesen und Feedback geben
Lies mehr Artikel auf unserer offiziellen Website – über [Issues](https://github.com/x-cmd/x-cmd/issues) kannst du deine Meinung einbringen.
:::

:::li Updates verfolgen
Folge den Artikeln auf unserer offiziellen Website sowie unserem [Bilibili](https://space.bilibili.com/2058520408) und unserem [YouTube-Kanal](https://www.youtube.com/@x-cmd), um über die neuesten Entwicklungen von X-CMD auf dem Laufenden zu bleiben.
:::

:::li GitHub Star
[Gib uns einen Star auf GitHub](https://github.com/x-cmd/x-cmd), damit mehr Leute von X-CMD erfahren.
:::
::::

## FAQ

:::::details Warum sind Beiträge in dieser Phase vorübergehend nicht möglich? {open}

Wir wissen die Begeisterung und die Erwartungen, die alle an X-CMD richten, sehr zu schätzen! Viele möchten sich an der Entwicklung von X-CMD beteiligen, und das freut uns sehr. Allerdings nehmen wir derzeit aus folgenden Gründen keine externen Beiträge an:

::::ol
:::li Konsistenz und hohe Qualität bewahren
Obwohl X-CMD modular aufgebaut ist, um die Komponenten voneinander zu entkoppeln, streben wir weiterhin ein sehr einheitliches Design, einheitliche Benennung und einheitliche Abläufe an – das ist entscheidend, um das Nutzererlebnis von Kommandozeilenwerkzeugen zu verbessern. Stell dir vor, wie frustrierend es wäre, wenn jede Anwendung einen anderen Schließen-Knopf hätte! Momentan arbeiten wir noch daran, die Terminologie, die Abläufe und das Design verwandter Produkte zu verstehen, und schärfen diese Details ständig an echten Fällen nach, damit X-CMD insgesamt konsistent und hochwertig bleibt.
:::

:::li Die Herausforderungen der POSIX-SHELL-Entwicklung
Im Vergleich zu anderen Programmiersprachen fehlen der POSIX-SHELL-Entwicklung ausgereifte Engineering-Standards. Das macht die Zusammenarbeit am Code und seine Wartung komplexer. Wir suchen aktiv nach Best Practices und etablieren standardisierte Entwicklungsprozesse, damit die Zusammenarbeit mit der Community in Zukunft besser gelingt.
:::

:::li Sicherheit und Vertrauen
Die Sicherheit von Open-Source-Projekten ist entscheidend. Der [xz-Injection-Vorfall](/de/pkg/security-20240329.md), der die Open-Source-Community vor einem Jahr erschüttert hat, hat uns das deutlich vor Augen geführt und uns vorsichtiger gemacht, was die Sicherheit des Codes und die Identitätsprüfung von Mitwirkenden angeht. Solange wir keine ausgereiften Sicherheitsmechanismen etabliert haben, können wir das potenzielle Risiko externer Beiträge nicht eingehen. Wir glauben, dass ein sicheres und verlässliches X-CMD wichtiger ist als eine schnell wachsende Community.
:::

:::li Planmäßige Öffnung
Wir verstehen die Begeisterung, die alle für die Teilnahme an Open-Source-Projekten mitbringen, und hoffen, X-CMD in Zukunft mit mehr Entwicklern gemeinsam aufzubauen. Wenn das Projekt reift, besser wird und mit dem Einsatz von LLM und anderen Technologien fortschreitet, werden wir den Beitragsprozess schrittweise öffnen und noch umfassendere Mechanismen für das Community-Management aufbauen. Wir glauben, dass eine hochwertige Basisversion die Grundlage für offene Zusammenarbeit ist. Wir arbeiten hart daran und hoffen, dieses Ziel bald zu erreichen!
:::
::::

:::::

:::details Ein paar aufrichtige Worte des Teams {open}

Wir freuen uns sehr, dass immer mehr Leute X-CMD nutzen. Dein Feedback und deine Anregungen helfen uns, X-CMD immer weiter zu verbessern.

Unser Team ist nicht groß, und es achtet mehr auf Produktqualität und Nutzererlebnis als auf großflächiges Marketing und große Werbekampagnen. Wir glauben, dass Empfehlungen von Nutzern die beste Verbreitungsmethode sind. Deine tatsächliche Nutzungserfahrung und deine Berichte sind für uns mehr wert als jede Werbung.

Natürlich kann ein größerer Einfluss der Community (etwa die Zahl der Bilibili-Abonnenten oder der GitHub-Sterne) uns helfen, mehr Ressourcen zu bekommen und alle besser zu bedienen. Wir hoffen außerdem, dass noch mehr Leute X-CMD kennenlernen und benutzen. Aber uns ist die langfristige Ansammlung von Vertrauen und Reputation wichtiger.

Wir haben viele Vorschläge zu Zusammenarbeit und Verbreitung erhalten, danke für deine Unterstützung. Im Moment konzentrieren wir uns eher auf die Verbesserung des Produkts selbst und auf den direkten Dialog mit den Nutzern. Zwar ist diese Vorgehensweise möglicherweise weniger effizient als großflächiges Marketing, aber sie erlaubt uns, die Bedürfnisse der Nutzer direkter zu verstehen und X-CMD dadurch besser zu verbessern.

Wenn dir X-CMD gefällt und du mitmachen möchtest, komm gern in unsere [Nutzer-Austauschgruppen](/de/start/community.md). Dort kannst du deine Nutzungserfahrung teilen, Vorschläge machen und sogar an der Entwicklung von X-CMD mitwirken. Deine Beteiligung ist für uns entscheidend.

:::

## Danke für deine Unterstützung

Danke für deine Unterstützung, wir freuen uns auf die Begegnung in den [Nutzer-Austauschgruppen](/de/start/community.md)!
