---
url: /pl/mod/host/cookbook-1.md
---

# x host - Zarządzanie lokalną tablicą hostów

Moduł `x host` służy do zarządzania relacją mapowania między lokalnymi nazwami hostów a adresami IP, ułatwiając lokalne rozwiązywanie nazw domen i testowanie. Udostępnia funkcje oglądania, dodawania, modyfikowania i usuwania mapowań nazw hostów.

::: warning
Uwaga:
1. Wszystkie bieżące operacje `x host` opierają się na pliku `/etc/hosts`; niektóre systemy używają innych plików do rozwiązywania nazw hostów, w takim przypadku moduł `x host` może nie działać.
2. Modyfikacja pliku `/etc/hosts` wpływa na cały system i dlatego wymaga uprawnień sudo.
:::

## Podgląd mapowań nazw hostów

Użyj polecenia `cat`, aby zobaczyć wszystkie bieżące mapowania nazwa hosta na adres IP:

```bash
x host cat
```

Można je skrócić do

```bash
x host
```

## Pobieranie adresu IP dla wskazanej nazwy hosta

Użyj polecenia `get`, aby pobrać adres IP przypisany do wskazanej nazwy hosta w lokalnej konfiguracji:

```bash
x host get localhost
```

Zwraca adres IP odpowiadający `localhost`. Możesz zastąpić `localhost` dowolną nazwą hosta, którą chcesz sprawdzić. Jeśli nazwa hosta nie ma mapowania, nie zostanie zwrócony żaden wynik. Polecenie poprosi Cię o podanie nazwy hosta, a listę kandydatów możesz uzyskać za pomocą `___x_cmd_host___advise_get_candidate`.

## Edycja mapowań nazw hostów

Użyj polecenia `ed`, aby dodawać, modyfikować lub usuwać mapowania nazw hostów.

### Dodawanie lub modyfikowanie mapowań

Użyj symbolu `=`, aby połączyć nazwę hosta z adresem IP, na przykład:

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

To dodaje lub modyfikuje mapowanie dla `hub.x-cmd.com`, wskazując na `192.168.3.1`. Jeśli `hub.x-cmd.com` już istnieje, jego adres IP zostanie zaktualizowany; w przeciwnym razie dodane zostanie nowe mapowanie.

### Usuwanie mapowań

Użyj prefiksu `-`, aby usunąć mapowanie dla wskazanej nazwy hosta:

```bash
x host ed -hub.x-cmd.com
```

To usuwa mapowanie dla `hub.x-cmd.com`.

## Przykłady użycia

Oto kilka przykładów poleceń `x host`:

::::ul
:::li Pokaż wszystkie mapowania
`x host cat`
:::

:::li Pobierz IP dla localhost
`x host get localhost`
:::

:::li Dodaj mapowanie dla hub.x-cmd.com
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li Usuń mapowanie dla hub.x-cmd.com
`x host ed -hub.x-cmd.com`
:::
::::

Dzięki modułowi `x host` możesz wygodnie zarządzać lokalnymi mapowaniami nazwa hosta na adres IP, upraszczając konfigurację środowisk lokalnego rozwoju i testowania.
