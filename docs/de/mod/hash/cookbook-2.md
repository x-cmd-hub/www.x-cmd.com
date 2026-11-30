---
url: /de/mod/hash/cookbook-2.md
---

# Ist MD5 sicher?

Im Bereich der Informationssicherheit ist die Speicherung und der Schutz von Passwörtern ein Kernthema. MD5 (Message-Digest Algorithm 5) wird als weit verbreitete Hashfunktion häufig zum Gegenstand von Sicherheitsdiskussionen: "Ist MD5 sicher?" Diese Frage lässt sich nicht einfach mit "ja" oder "nein" beantworten; es hängt vom konkreten Anwendungsszenario und der Implementierung ab. Dieser Artikel beleuchtet die Sicherheit von MD5 und zeigt, welche sichereren Verfahren wir für moderne Passwortspeicherung und Datenintegritätsprüfung anwenden sollten.

## TLDR

1.  Für Informations-Digest-Szenarien hat es weiterhin seinen Nutzen (aber Kollisionsrisiken beachten; nicht für Hochsicherheitsszenarien geeignet).
2.  Für die Passwortspeicherung -- unsicher.
3.  Für den Schutz vor Manipulation -- anfällig für Hash-Kollisionen, unsicher.

## Wesen und Grenzen von MD5

MD5 ist eine kryptografische Hashfunktion, die eine Eingabe beliebiger Länge (etwa ein Passwort oder eine Datei) entgegennimmt und eine Ausgabe fester Länge (128 Bit, üblicherweise als 32-stellige Hexadezimalzahl dargestellt) erzeugt, den sogenannten Hash-Wert oder Message Digest. MD5 wurde ursprünglich zur Prüfung der Datenintegrität entworfen, also um den MD5-Wert einer Datei mit einem bekannten Wert zu vergleichen und festzustellen, ob sie bei der Übertragung manipuliert wurde.

**Eigenschaften von MD5:**
1.  **Einwegfunktion:** Theoretisch ist es unmöglich, aus dem Hash-Wert die ursprüngliche Eingabe zurückzurechnen.
2.  **Feste Ausgabelänge:** Unabhängig von der Länge der Eingabe hat der ausgegebene Hash-Wert immer dieselbe Länge.
3.  **Avalanche-Effekt:** Schon eine kleine Änderung der ursprünglichen Eingabe führt zu einem völlig anderen Hash-Wert.
4.  **Schnelle Berechnung:** MD5 ist bei der Berechnung sehr effizient.

Allerdings werden MD5s "Tempo" und "Einwegcharakter" paradoxerweise im Umfeld der Passwortspeicherung zu Sicherheitslücken.

## MD5 zur Passwortspeicherung: Warum es nicht mehr empfohlen wird

Früher wurde MD5 wegen seiner Einweg-Eigenschaft häufig zur Passwortspeicherung verwendet. Entwickler glaubten, dass Angreifer die Benutzerpasswörter nicht direkt erhalten könnten, selbst wenn die Datenbank durchsickert, solange nur der MD5-Hash des Passworts gespeichert war. Mit den Fortschritten der Rechenleistung und der Angriffstechniken gilt MD5 jedoch nicht mehr als sicherer Passwort-Hashing-Algorithmus, zumal nicht ohne zusätzliche Schutzmaßnahmen.

**Der Hauptgrund liegt im "Rainbow-Table-Angriff":**

Eine Rainbow Table ist eine vorberechnete Tabelle von Hash-Werten und den zugehörigen ursprünglichen Eingaben (Passwörtern). Weil die MD5-Berechnung sehr schnell ist, können Angreifer im Voraus eine riesige Datenbank mit gängigen Passwörtern und ihren MD5-Hash-Werten erzeugen. Sobald ausgeleakte MD5-Hash-Werte vorliegen, finden Angreifer das passende Originalpasswort durch einfaches Nachschlagen in der Rainbow Table, ganz ohne komplexe Berechnungen.

Ist dein Passwort beispielsweise "password123", lautet sein MD5-Hash-Wert `202cb962ac59075b964b07152d234b70`. Ein Angreifer muss diesen Hash-Wert nur in einer Rainbow Table nachschlagen, um zügig das zugehörige Originalpasswort zu finden.

### "Salting": Der erste Schritt zu sicherem Passwort-Hashing

Um Rainbow-Table-Angriffe zu erschweren, wurde das Konzept des "Salting" eingeführt.

**Was ist ein "Salt"?**
Ein "Salt" ist eine zufällig erzeugte Zeichenkette, die vor der Hash-Berechnung mit dem ursprünglichen Passwort des Benutzers kombiniert wird (typischerweise durch Verketten). Der Salt-Wert ist für jeden Benutzer eindeutig und wird gewöhnlich zusammen mit dem Hash-Wert in der Datenbank gespeichert (im Klartext, denn sein Zweck ist es, die Komplexität des Hashes zu erhöhen, nicht ihn geheim zu halten).

**Wie wirkt Salting gegen Rainbow Tables?**
Durch Salting entstehen selbst dann völlig unterschiedliche endgültige Hash-Werte, wenn zwei Benutzer dasselbe Passwort setzen. Angreifer können also nicht mehr mit einer einzigen generischen Rainbow Table sämtliche Passwörter knacken. Sie müssten für jeden eindeutigen Salt-Wert eine eigene Rainbow Table erzeugen, was den Rechenaufwand und den Speicherbedarf des Angriffs deutlich erhöht und ihn damit unpraktikabel macht.

**Beispiel:**
*   Benutzer A, Passwort: "password123", Salt: "abcde" -> MD5("password123abcde") -> Hash-Wert A
*   Benutzer B, Passwort: "password123", Salt: "fghij" -> MD5("password123fghij") -> Hash-Wert B

Hash-Wert A und Hash-Wert B werden völlig verschieden sein.

### Sicherere Passwort-Hashing-Algorithmen: langsame Hashfunktionen

Obwohl Salting Rainbow Tables wirksam entgegenwirkt, bleibt die hohe Geschwindigkeit von MD5 eine Schwäche. Angreifer können gesalzene MD5-Hashes weiterhin per Brute-Force knacken (Passwörter einzeln durchprobieren und ihre Hash-Werte berechnen). Weil die MD5-Berechnung schnell ist, kann ein Angreifer Milliarden von Passwortkombinationen pro Sekunde durchprobieren.

Modernes Passwort-Storage empfiehlt deshalb "langsame Hashfunktionen", auch "adaptive Hashfunktionen" oder "Key Derivation Functions" (KDFs) genannt. Diese Algorithmen sollen bewusst mehr Rechenressourcen (CPU-Zeit, Arbeitsspeicher) verbrauchen und bremsen so Brute-Force-Angriffe deutlich aus.

**Zu den gängigen langsamen Hash-Algorithmen gehören:**
1.  **bcrypt:** Basiert auf dem Blowfish-Chiffrieralgorithmus und steuert die Anzahl der Berechnungsiterationen über einen "work factor" beziehungsweise "cost factor", der je nach Hardwareleistung dynamisch angepasst werden kann, um eine bestimmte Berechnungszeit zu erhalten.
2.  **scrypt:** Erhöht neben dem CPU-Verbrauch auch den Speicherverbrauch und macht großflächige parallele Angriffe mit spezialisierter Hardware (etwa GPUs) schwieriger.
3.  **Argon2:** Sieger des Password Hashing Competition (PHC) von 2015, bietet höhere Sicherheit und Flexibilität und erlaubt die Konfiguration von CPU-Zeit, Speicher und Parallelität.

Alle diese Algorithmen bringen eingebaute Salt-Mechanismen mit und erlauben, ihre "Langsamkeit" über Iterationszahlen oder Speicherverbrauch anzupassen, sodass sie den zukünftigen Fortschritten der Rechenleistung standhalten.

### Nach einem Datenbankleck: Warum ist das Knacken von Passwörtern überhaupt relevant?

Manche fragen sich: "Die Datenbank ist ohnehin kompromittiert und die Daten sind ausgelaufen, wozu also Passwörter knacken?" Diese Frage ist berechtigt, denn der Schaden geknackter Passwörter geht weit über den ursprünglichen Leak hinaus:

1.  **Zugriff auf reguläre Webseiten:** Sind Passwörter geknackt, können Angreifer sie direkt nutzen, um sich bei der betroffenen Website einzuloggen, Benutzerinformationen abgreifen, unerlaubte Handlungen vornehmen oder sich sogar als Benutzer ausgeben.
2.  **"Credential-Stuffing"-Angriffe:** Das ist einer der häufigsten Folgeangriffe. Viele Benutzer verwenden gewohnheitsmäßig über verschiedene Websites hinweg dasselbe oder ähnliche Passwörter. Angreifer nutzen die von einer Website (Site A) geknackten Benutzernamen und Passwörter, um sich bei anderen Websites (Site B, Site C usw.) einzulogieren. Wegen der weit verbreiteten Wiederverwendung von Passwörtern ist die Erfolgsquote solcher Angriffe sehr hoch, was zur Übernahme von Konten auf mehreren Plattformen führen kann.
3.  **Identitätsdiebstahl:** Zusammen mit anderen ausgelaufenen Daten (etwa Name, E-Mail-Adresse, Telefonnummer) helfen geknackte Passwörter Angreifern dabei, ein vollständigeres Benutzerprofil zu erstellen und so tiefergehenden Identitätsdiebstahl oder Betrug zu ermöglichen.

### Umfassende Abwehrstrategien

Um die Passwortsicherheit der Benutzer zu maximieren, sollten Entwickler und Benutzer gleichermaßen eine mehrschichtige Abwehrstrategie verfolgen:

**Für Entwickler:**
1.  **Moderne langsame Hash-Algorithmen verwenden:** Schnelle Hash-Algorithmen wie MD5 und SHA-1 aufgeben und zu bcrypt, scrypt oder Argon2 wechseln.
2.  **Salting erzwingen:** Für jeden Benutzer einen eindeutigen, ausreichend langen Zufallswert als Salt erzeugen und zusammen mit dem Hash-Wert speichern.
3.  **Iterationszahl/Work Factor anpassen:** Iterationszahl oder Work Factor des Hash-Algorithmus regelmäßig anhand der Serverleistung und der Sicherheitsanforderungen bewerten und anpassen, damit die Berechnungszeit in einem akzeptablen Bereich bleibt (etwa 200-500 Millisekunden pro Hash-Berechnung).
4.  **Multi-Faktor-Authentifizierung (MFA) umsetzen:** Benutzern MFA-Optionen wie SMS-Bestätigungscodes, TOTP (etwa Google Authenticator) oder Hardware-Schlüssel anbieten. Selbst wenn Passwörter geknackt wurden, kann MFA unbefugte Logins wirksam verhindern.
5.  **Anmeldeversuche begrenzen:** Brute-Force- und Credential-Stuffing-Angriffe verhindern.
6.  **Regelmäßige Sicherheitsaudits:** Scans auf Sicherheitslücken und Penetrationstests am System durchführen.

**Für Benutzer:**
1.  **Eindeutige und komplexe Passwörter verwenden:** Für jeden wichtigen Online-Dienst ein anderes, ausreichend langes und komplexes Passwort mit Groß- und Kleinbuchstaben, Ziffern und Sonderzeichen setzen.
2.  **Multi-Faktor-Authentifizierung (MFA) aktivieren:** Wenn eine Website MFA-Optionen anbietet, solltest du sie unbedingt einschalten. Das ist eine der effektivsten Möglichkeiten, Kontodiebstahl zu verhindern.
3.  **Einen Passwortmanager nutzen:** Passwortmanager helfen dabei, komplexe und eindeutige Passwörter zu erzeugen und zu speichern, und senken das Risiko der Passwortwiederverwendung deutlich.
4.  **Vorsicht bei Phishing-Angriffen:** Keine verdächtigen Links anklicken und keine Passwörter auf unbekannten Websites eingeben.

## Manipulationsschutz -- Hash-Kollisionen: Warum MD5 nicht mehr verlässlich ist?

MD5 wurde zunächst breit für die Prüfung der Datenintegrität verwendet. Beim Herunterladen von Software oder Dateien wurde etwa eine MD5-Prüfsumme mitgeliefert. Benutzer konnten den MD5-Wert der heruntergeladenen Datei berechnen und mit der offiziellen Prüfsumme vergleichen, um festzustellen, ob die Datei bei der Übertragung manipuliert worden war. Dieser Mechanismus beruht auf der "Kollisionsresistenz" der Hashfunktion, also darauf, dass es äußerst schwierig ist, zwei verschiedene Eingaben zu finden, die denselben Hash-Wert erzeugen.

Allerdings wurde diese Eigenschaft von MD5 im Jahr 2004 vom Team chinesischer Kryptografen um Professor Xiaoyun Wang gebrochen, danach kamen praktischere "Chosen-Prefix-Kollisions"-Angriffe auf.

### MD5 im alltäglichen Manipulationsschutz (und warum er versagt hat)

Nehmen wir ein gängiges Szenario: Du möchtest eine wichtige Datei herunterladen, etwa ein 1 GB großes Linux-Systemabbild (ISO-Datei), um ein Betriebssystem zu installieren.

**Früher (als MD5 als sicher galt) lief der Manipulationsschutz so ab:**

1.  **Offizielle Veröffentlichung:** Die offizielle Website der Linux-Distribution veröffentlicht die Systemabbilddatei und stellt gleichzeitig ihren MD5-Hash-Wert bereit (oft MD5-Prüfsumme oder MD5sum genannt). Dieser MD5-Wert war wie ein eindeutiger "digitaler Fingerabdruck" für genau diese Datei.
    *   Beispielsweise könnte die offizielle Website angeben:
        *   `Linux_Distro_v1.0.iso`
        *   `MD5: 202cb962ac59075b964b07152d234b70` (Dies ist ein Beispiel für einen MD5-Wert)

2.  **Download durch den Benutzer:** Du lädst die 1 GB große Linux-Abbilddatei von der offiziellen Website herunter.

3.  **Prüfung durch den Benutzer:** Nach abgeschlossenem Download machst du dir Sorgen, die Datei könnte während des Downloads manipuliert worden sein (etwa weil die Website gehackt wurde oder du über ein unsicheres öffentliches WLAN geladen hast und die Datei unterwegs bösartig verändert wurde). Zur Prüfung würdest du ein Werkzeug verwenden (etwa den Befehl `certutil -hashfile` unter Windows oder den Befehl `md5sum` unter Linux/macOS), um den MD5-Hash-Wert deiner heruntergeladenen Datei zu berechnen.

4.  **Vergleich der Ergebnisse:**
    *   Wenn der von dir berechnete MD5-Wert **exakt mit dem der offiziellen Website übereinstimmt**, kommst du zu dem Schluss: "Super! Meine heruntergeladene Datei ist vollständig und von niemandem verändert; ich kann sie bedenkenlos verwenden."
    *   Wenn der von dir berechnete MD5-Wert **nicht mit dem der offiziellen Website übereinstimmt**, weißt du: "Oh nein! Die Datei ist beim Download möglicherweise beschädigt oder bösartig manipuliert worden. Ich kann sie nicht verwenden und muss sie neu herunterladen oder eine andere Quelle suchen."

**Die Absicht hinter diesem Ablauf war gut und stützte sich auf den "Avalanche-Effekt" und die "Kollisionsresistenz" von MD5:**
*   **Avalanche-Effekt:** Ändert sich auch nur ein einziges Byte des Dateiinhalts, ändert sich der MD5-Wert drastisch.
*   **Kollisionsresistenz (Idealfall):** Theoretisch ist es äußerst schwierig, fast unmöglich, zwei verschiedene Dateien mit demselben MD5-Wert zu finden.

### Das Kollisionsproblem von MD5: Warum ist es nicht mehr sicher?

Allerdings wurde die "Kollisionsresistenz" von MD5 im Jahr 2004 vom Team chinesischer Kryptografen um Professor Xiaoyun Wang gebrochen. Das bedeutet: **Angreifer können heute relativ leicht zwei völlig verschiedene Dateien konstruieren, die denselben MD5-Hash-Wert erzeugen - eine "Kollision".**

**Was bedeutet das für den Manipulationsschutz?**

Stell dir vor, ein Angreifer möchte, dass du eine Linux-Abbilddatei mit einem Virus herunterlädst, will aber nicht, dass du es bemerkst. So geht das:

1.  **Schaddatei vorbereiten:** Der Angreifer besorgt sich zunächst die saubere Linux-Abbilddatei aus der offiziellen Quelle.
2.  **Kollision erzeugen:** Der Angreifer nutzt die MD5-Kollisionsschwachstelle aus, um mühsam eine **schadhafte Linux-Abbilddatei mit Virus** zu konstruieren. Diese schadhafte Datei unterscheidet sich inhaltlich völlig von der offiziellen sauberen Datei, aber dennoch kann der Angreifer sicherstellen, dass der MD5-Hash-Wert dieser schadhaften Datei **exakt mit dem MD5-Hash-Wert der offiziellen sauberen Datei übereinstimmt!**
3.  **Datei austauschen:** Der Angreifer tauscht auf irgendeine Weise (etwa durch Kompromittierung der offiziellen Website und Austausch der Datei, auf die der Download-Link zeigt, oder durch einen "Man-in-the-Middle-Angriff" auf deine unsichere Netzwerkverbindung, wobei die Datei während des Downloads heimlich ersetzt wird) die offizielle saubere Datei gegen seine präparierte schadhafte Datei aus.
4.  **Benutzer getäuscht:** Wenn du diese ausgetauschte schadhafte Datei herunterlädst, berechnest du wie gewohnt ihren MD5-Wert. Weil der Angreifer ihn sorgfältig konstruiert hat, **passt der von dir berechnete MD5-Wert perfekt zum MD5-Wert der offiziellen Website!**
5.  **Folgen:** Du glaubst fälschlich, die Datei sei sicher und unverändert, und installierst dann selbstbewusst dieses virenverseuchte Betriebssystem. Dein Rechner wird infiziert, Daten werden gestohlen, oder er wird Teil eines Botnets.

**Kurz gesagt, das Kollisionsproblem von MD5 lässt sich so beschreiben:** Früher hatte jede Datei einen eindeutigen Fingerabdruck, und durch den Vergleich der Fingerabdrücke konntest du erkennen, ob eine Datei ausgetauscht worden war. Heute kann aber ein geschickter Fälscher zwei völlig verschiedene Dateien erzeugen, die **identische Fingerabdrücke haben**. Prüfst du nur den Fingerabdruck, kannst du Original und Fälschung nicht unterscheiden.

Deshalb eignet sich MD5 nicht mehr für die Integritätsprüfung und den Manipulationsschutz bei Hochsicherheitsdaten. Für solche Anwendungen wird dringend empfohlen, sicherere Hash-Algorithmen wie SHA-256, SHA-3 oder BLAKE2 zu verwenden, denen derzeit noch ausreichende Kollisionsresistenz zugeschrieben wird.
