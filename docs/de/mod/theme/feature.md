---
url: /de/mod/theme/feature.md
---
# x theme feature

Funktionen des aktuellen Themes verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | Globale Theme-Funktion festlegen. Wird keine Terminal-Umgebung angegeben, wird der Wert der Standard-Terminal-Umgebung geändert. |
| [x theme feature try](#x-theme-feature-try) | Theme-Funktion der aktuellen Terminal-Umgebung festlegen |
| [x theme feature reload](#x-theme-feature-reload) | Funktionskonfiguration der aktuellen Umgebung neu laden |
| [x theme feature cat](#x-theme-feature-cat) | Globale Feature-Konfigurationsdatei anzeigen |
| [x theme feature get](#x-theme-feature-get) | Den Wert der angegebenen Funktion in der aktuellen Umgebung abrufen |


### x theme feature use

Globale Theme-Funktion festlegen. Wird keine Terminal-Umgebung angegeben, wird der Wert der Standard-Terminal-Umgebung geändert.



::: tip Beim Anpassen eines Symbol-Topics lautet das Format des Symbols (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP kann ein beliebiges einzelnes Zeichen sein
z.B. symbol --custom /$/$/%/
:::


- **Beispiele**:

Globale Theme-Funktion so festlegen, dass transiente Funktionen standardmäßig aktiviert sind

```sh
x theme feature use transient_enable always
```

Globale Theme-Funktion so festlegen, dass transiente Funktionen standardmäßig deaktiviert sind

```sh
x theme feature use transient_enable never
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | Transiente Funktion aktivieren |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | Transiente cwd-Funktion aktivieren, dann gibt es in verschiedenen Verzeichnissen Hinweise. |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | Transiente cwd-Funktion aktivieren, dann wird die Zeit in transient ps1 angezeigt |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | Symbol-Funktion auswählen |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | Emoji-Funktion auswählen |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | Standard-zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | Ausführungszeit des Befehls aufzeichnen, nur ein Teil der Themen unterstützt diese Funktion |


### x theme feature use transient_enable

Transiente Funktion aktivieren


- **Verwendung**:

```sh
x theme feature use transient_enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

Transiente cwd-Funktion aktivieren, dann gibt es in verschiedenen Verzeichnissen Hinweise.


- **Verwendung**:

```sh
x theme feature use transient_cwd <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

Transiente cwd-Funktion aktivieren, dann wird die Zeit in transient ps1 angezeigt


- **Verwendung**:

```sh
x theme feature use transient_time <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

Symbol-Funktion auswählen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | Ein vorhandenes Symbol-Topic auswählen |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | Benutzerdefiniertes Symbol-Topic |


### x theme feature use symbol --topic

Ein vorhandenes Symbol-Topic auswählen


- **Verwendung**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Topics<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

Benutzerdefiniertes Symbol-Topic


- **Verwendung**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Symbolzeichenkette |


### x theme feature use emoji

Emoji-Funktion auswählen


- **Beispiele**:

Kaffee-Emoji für das aktuelle Thema verwenden

```sh
x theme feature try emoji ☕
```

Curl verwenden, um ein Wetter-Emoji für das aktuelle Thema zu erhalten

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Verwendung**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzerdefiniertes Emoji<br>`undefined` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | Ein vorhandenes Emoji-Topic auswählen |


### x theme feature use emoji --topic

Ein vorhandenes Emoji-Topic auswählen


- **Verwendung**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Topics |


### x theme feature use zshplugin

Standard-zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Verwendung**:

```sh
x theme feature use zshplugin <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

Ausführungszeit des Befehls aufzeichnen, nur ein Teil der Themen unterstützt diese Funktion


- **Verwendung**:

```sh
x theme feature use exectime <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

Theme-Funktion der aktuellen Terminal-Umgebung festlegen



::: tip Beim Anpassen eines Symbol-Topics lautet das Format des Symbols (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP kann ein beliebiges einzelnes Zeichen sein
z.B. symbol --custom /$/$/%/
:::


- **Beispiele**:

Das Theme der aktuellen Terminal-Umgebung festlegen. Die transiente Funktion ist standardmäßig aktiviert.

```sh
x theme feature try transient_enable always
```

Das Theme der aktuellen Terminal-Umgebung festlegen. Die transiente Funktion ist standardmäßig deaktiviert.

```sh
x theme feature try transient_enable never
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | Transiente Funktion aktivieren |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | Transiente cwd-Funktion aktivieren, dann gibt es in verschiedenen Verzeichnissen Hinweise. |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | Transiente cwd-Funktion aktivieren, dann wird die Zeit in transient ps1 angezeigt |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | Symbol-Funktion auswählen |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | Emoji-Funktion auswählen |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | Standard-zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | Ausführungszeit des Befehls aufzeichnen, nur ein Teil der Themen unterstützt diese Funktion |


### x theme feature try transient_enable

Transiente Funktion aktivieren


- **Verwendung**:

```sh
x theme feature try transient_enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

Transiente cwd-Funktion aktivieren, dann gibt es in verschiedenen Verzeichnissen Hinweise.


- **Verwendung**:

```sh
x theme feature try transient_cwd <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

Transiente cwd-Funktion aktivieren, dann wird die Zeit in transient ps1 angezeigt


- **Verwendung**:

```sh
x theme feature try transient_time <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

Symbol-Funktion auswählen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | Ein vorhandenes Symbol-Topic auswählen |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | Benutzerdefiniertes Symbol-Topic |


### x theme feature try symbol --topic

Ein vorhandenes Symbol-Topic auswählen


- **Verwendung**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Topics<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

Benutzerdefiniertes Symbol-Topic


- **Verwendung**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Symbolzeichenkette |


### x theme feature try emoji

Emoji-Funktion auswählen


- **Beispiele**:

Kaffee-Emoji für das aktuelle Thema verwenden

```sh
x theme feature try emoji ☕
```

Curl verwenden, um ein Wetter-Emoji für das aktuelle Thema zu erhalten

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Verwendung**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzerdefiniertes Emoji<br>`undefined` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | Ein vorhandenes Emoji-Topic auswählen |


### x theme feature try emoji --topic

Ein vorhandenes Emoji-Topic auswählen


- **Verwendung**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Topics |


### x theme feature try zshplugin

Standard-zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Verwendung**:

```sh
x theme feature try zshplugin <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

Ausführungszeit des Befehls aufzeichnen, nur ein Teil der Themen unterstützt diese Funktion


- **Verwendung**:

```sh
x theme feature try exectime <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

Funktionskonfiguration der aktuellen Umgebung neu laden


- **Verwendung**:

```sh
x theme feature reload
```

### x theme feature cat

Globale Feature-Konfigurationsdatei anzeigen


- **Verwendung**:

```sh
x theme feature cat
```

### x theme feature get

Den Wert der angegebenen Funktion in der aktuellen Umgebung abrufen


- **Verwendung**:

```sh
x theme feature get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Funktion<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
