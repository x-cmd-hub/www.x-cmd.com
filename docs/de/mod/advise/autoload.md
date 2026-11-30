---
url: /de/mod/advise/autoload.md
---
# x advise autoload

Den automatischen Lademodus für x-cmd-Befehlsvervollständigungen verwalten


::: tip auto: Automatisches Laden (Standard). Vor dem Laden von x-cmd/advise und bash/zsh-completion wird geprüft, ob bash/zsh-completion und carapace bereits geladen sind, damit sie nicht von den x-cmd-VOLLSTÄNDIGKEITEN überschrieben werden.
all: Lädt alle VOLLSTÄNDIGKEITEN, einschließlich x-cmd-Befehlen sowie x-cmd/advise und bash/zsh-completion.

x: Lädt nur die x-cmd-Befehlsvervollständigungen, ohne x-cmd/advise und bash/zsh-completion zu laden.

never: Deaktiviert alle VOLLSTÄNDIGKEITsfunktionen der x-cmd-Befehle.
:::


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | Den aktuellen automatischen Lademodus abrufen (Standard ist auto) |
| [x advise autoload set](#x-advise-autoload-set) | Den aktuellen automatischen Lademodus festlegen |


### x advise autoload get

Den aktuellen automatischen Lademodus abrufen (Standard ist auto)


- **Verwendung**:

```sh
x advise autoload get
```

### x advise autoload set

Den aktuellen automatischen Lademodus festlegen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | Automatisches Laden (Standard). Vor dem Laden von x-cmd/advise und bash/zsh-completion wird geprüft, ob bash/zsh-completion und carapace bereits geladen sind, damit sie nicht von den x-cmd-VOLLSTÄNDIGKEITEN überschrieben werden |
| [x advise autoload set all](#x-advise-autoload-set-all) | Lädt alle VOLLSTÄNDIGKEITEN, einschließlich x-cmd-Befehlen sowie x-cmd/advise und bash/zsh-completion |
| [x advise autoload set x](#x-advise-autoload-set-x) | Lädt nur die x-cmd-Befehlsvervollständigungen, ohne x-cmd/advise und bash/zsh-completion zu laden |
| [x advise autoload set never](#x-advise-autoload-set-never) | Deaktiviert alle VOLLSTÄNDIGKEITsfunktionen der x-cmd-Befehle |


### x advise autoload set auto

Automatisches Laden (Standard). Vor dem Laden von x-cmd/advise und bash/zsh-completion wird geprüft, ob bash/zsh-completion und carapace bereits geladen sind, damit sie nicht von den x-cmd-VOLLSTÄNDIGKEITEN überschrieben werden


- **Verwendung**:

```sh
x advise autoload set auto
```

### x advise autoload set all

Lädt alle VOLLSTÄNDIGKEITEN, einschließlich x-cmd-Befehlen sowie x-cmd/advise und bash/zsh-completion


- **Verwendung**:

```sh
x advise autoload set all
```

### x advise autoload set x

Lädt nur die x-cmd-Befehlsvervollständigungen, ohne x-cmd/advise und bash/zsh-completion zu laden


- **Verwendung**:

```sh
x advise autoload set x
```

### x advise autoload set never

Deaktiviert alle VOLLSTÄNDIGKEITsfunktionen der x-cmd-Befehle


- **Verwendung**:

```sh
x advise autoload set never
```