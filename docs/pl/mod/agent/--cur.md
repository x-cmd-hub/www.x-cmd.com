---
url: /pl/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

Konfiguracja tymczasowa (tylko dla bieżącej sesji powłoki, nie zapisywana do pliku)


::: info `--cur` tymczasowo przełącza narzędzie AI tylko dla bieżącej sesji terminala.
Nadpisuje --cfg bez zmiany zapisanych ustawień domyślnych.

Przykład: `x agent --cur set zero_harness=codex`, a następnie `x agent request "test"` — używa codex bez zmiany ustawień domyślnych
:::


## Przykłady

Przykład: tymczasowo przełącz na kimi-cli (tylko bieżący terminal)

```sh
x agent --cur set zero_harness=kimi-cli
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | Ustaw tymczasowe wartości konfiguracji |


### x agent --cur set

Ustaw tymczasowe wartości konfiguracji


- **Użycie**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | Tymczasowe domyślne narzędzie AI |


### x agent --cur set zero_harness=

Tymczasowe domyślne narzędzie AI


- **Użycie**:

```sh
x agent --cur set zero_harness=
```