---
url: /pl/start/airgap.md
---

# Instalacja air-gap

Aby zainstalować x-cmd bez dostępu do internetu, masz dwie możliwości:

- **Opcja 1**: wdrożenie jednym poleceniem przez SSH (x-cmd zainstalowany na maszynie zewnętrznej)
- **Opcja 2**: ręczny pakiet instalacyjny (x-cmd nie jest zainstalowany na maszynie zewnętrznej)

## Opcja 1: wdrożenie jednym poleceniem przez SSH

Jeśli już korzystasz z x-cmd, to najszybsza metoda.

::::ol
:::li Uruchom polecenie wdrożenia
Wypchnij z maszyny zewnętrznej na maszynę docelową:

```bash
x ssh setup user@hostname
```

Ta operacja automatycznie: pakuje kod x-cmd → wysyła przez SSH/SCP → uruchamia instalację → konfiguruje uruchamianie.
:::

:::li Zweryfikuj instalację
Zaloguj się przez SSH na maszynę docelową i sprawdź:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip Wymagania wstępne
- Na maszynie zewnętrznej zainstalowano x-cmd
- Można zalogować się przez SSH na maszynę docelową
- Przenoszony jest wyłącznie kod, **a nie** własne konfiguracje
:::

## Opcja 2: ręczny pakiet instalacyjny

Jeśli nie masz jeszcze x-cmd albo nie możesz logować się przez SSH do maszyn wewnętrznych, skorzystaj z pakietu instalacyjnego.

::::ol
:::li Pobierz, przenieś i zainstaluj
Pobierz na maszynie zewnętrznej, przenieś do wewnętrznej i zainstaluj:

```bash
# 1. Pobierz na maszynie zewnętrznej
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. Skopiuj latest.tgz na maszynę wewnętrzną, następnie rozpakuj i zainstaluj
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li Zweryfikuj instalację
Przeładuj konfigurację shella:

```bash
source ~/.bashrc
x version
```
:::
::::

## Porównanie

| Aspekt | Opcja 1: wdrożenie przez SSH | Opcja 2: pakiet ręczny |
|--------|-------------------------|--------------------------|
| Wymaganie | Maszyna zewnętrzna **ma** x-cmd | Maszyna zewnętrzna **nie musi** mieć x-cmd |
| Sieć | Wymaga SSH | Całkowicie offline |
| Kroki | Jedno polecenie | Pobierz → Przenieś → Rozpakuj → Zainstaluj |
| Zastosowanie | Maszyny wewnętrzne dostępne przez SSH | W pełni odizolowane środowiska |

## Funkcje dostępne po instalacji

Następujące funkcje działają w pełni offline:

::::ul
:::li Doświadczenie shella
dostosowywanie [theme](/pl/mod/theme.md), inteligentne dopełnianie Tabem, podświetlanie składni, ulepszona historia, szybkie przeskakiwanie między katalogami
:::

:::li Narzędzia plikowe i systemowe
ulepszone listowanie plików ([ls](/pl/mod/ls.md)), operacje na ścieżkach ([path](/pl/mod/path.md)), podgląd procesów ([ps](/pl/mod/ps.md)), zajętość dysku ([df](/pl/mod/df.md))
:::

:::li Narzędzia programistyczne
ulepszenia Gita ([git](/pl/mod/git.md)), konfiguracja Gita ([gitconfig](/pl/mod/gitconfig.md)), hooki Gita ([githook](/pl/mod/githook.md)), skróty Dockera ([docker](/pl/mod/docker.md))
:::

:::li AI i lokalne LLM
wsparcie dla lokalnego frameworka LLM ([llmf](/pl/mod/llmf.md)) — wywoływanie lokalnie uruchomionych modeli open source
:::
::::

:::warning Ograniczone funkcje
Wymagają dostępu do internetu:
- Instalowanie pakietów ([env](/pl/mod/env.md), [install](/pl/mod/install.md))
:::

## Dalsza lektura

- [Pierwsze kroki z modułami](/pl/mod/get-started.md) — dowiedz się więcej o modułach x-cmd
- [Moduł theme](/pl/mod/theme.md) — konfiguruj wygląd terminala
- [Moduł LLMF](/pl/mod/llmf.md) — wsparcie dla lokalnego frameworka LLM
