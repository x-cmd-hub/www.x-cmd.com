---
url: /pl/mod/root/repoint.md
---
# x root repoint

Zarządzanie tym, dokąd rzeczywiście wskazuje katalog główny x-cmd (`___X_CMD_ROOT`) — przeniesienie folderu instancji głównej w inne miejsce z pozostawieniem dowiązania symbolicznego w pierwotnej lokalizacji

## Przykłady

Pokaż rzeczywistą ścieżkę, na którą wskazuje katalog główny x-cmd

```sh
x root repoint
```

Przenieś folder instancji głównej do ~/disk2/x-cmd-root; pierwotna ścieżka ___X_CMD_ROOT pozostaje dowiązaniem symbolicznym wskazującym na niego

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Cofnij repoint, przenosząc folder instancji głównej z powrotem na ścieżkę domyślną

```sh
x root repoint revoke
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | Pokaż rzeczywistą ścieżkę, na którą wskazuje katalog główny x-cmd (prawdziwą ścieżkę po rozwiązaniu dowiązań symbolicznych) |
| [x root repoint apply](#x-root-repoint-apply) | Przenieś folder instancji głównej x-cmd do ścieżki docelowej i spraw, aby `___X_CMD_ROOT` wskazywał na niego przez dowiązanie symboliczne (ścieżka docelowa nie może istnieć) |
| [x root repoint revoke](#x-root-repoint-revoke) | Cofnij repoint — przenieś folder instancji głównej z powrotem na domyślną ścieżkę `___X_CMD_ROOT` i usuń dowiązanie symboliczne |


### x root repoint current

Pokaż rzeczywistą ścieżkę, na którą wskazuje katalog główny x-cmd (prawdziwą ścieżkę po rozwiązaniu dowiązań symbolicznych)


- **Użycie**:

```sh
x root repoint current
```

### x root repoint apply

Przenieś folder instancji głównej x-cmd do ścieżki docelowej i spraw, aby `___X_CMD_ROOT` wskazywał na niego przez dowiązanie symboliczne (ścieżka docelowa nie może istnieć)


- **Przykłady**:

Ścieżka do folderu docelowego (nie może istnieć; tworzony automatycznie podczas przenoszenia)

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Użycie**:

```sh
x root repoint apply <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Przenieś folder instancji głównej do ~/disk2/x-cmd-root; `___X_CMD_ROOT` staje się dowiązaniem symbolicznym wskazującym na niego |


### x root repoint revoke

Cofnij repoint — przenieś folder instancji głównej z powrotem na domyślną ścieżkę `___X_CMD_ROOT` i usuń dowiązanie symboliczne


- **Przykłady**:

Przenieś z powrotem na ścieżkę domyślną, przywracając `___X_CMD_ROOT` jako rzeczywisty folder

```sh
x root repoint revoke
```

- **Użycie**:

```sh
x root repoint revoke
```