---
url: /pl/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## Przegląd

tcsh to shell C z programowalnym dopełnianiem wiersza poleceń, edycją wiersza poleceń i innymi funkcjami. Zestaw narzędzi x-cmd integruje się z tcsh, aby wzbogacić jego funkcjonalność i wrażenia użytkownika.

## Instalowanie x-cmd

::::ol
:::li Z użyciem curl
Pobierz i zainstaluj x-cmd w tcsh za pomocą curl:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li Z użyciem wget
Pobierz i zainstaluj x-cmd w tcsh za pomocą wget:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li Aktywowanie istniejącej instalacji x-cmd
Jeśli x-cmd jest już zainstalowany, ale polecenia nie są znajdowane w tcsh, uruchom następujące polecenie, aby go aktywować:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## Najczęściej zadawane pytania

:::details Status obsługi {open}
**Obsługiwane systemy/środowiska:** Linux, MacOS, WSL, Cygwin, MSYS2 (np. Gitbash)

**Narzędzia udostępniane przez x-cmd:**
- [Opakowania typowych poleceń](/pl/mod/zuz.md): cd, ip, ps, tar, apt, brew itd. — sprytniejsze niż natywne polecenia
- [Lekkie zarządzanie pakietami](/pl/pkg/.md): zaimplementowane w shellu i awk, aby szybko pozyskiwać popularne oprogramowanie
- [Praktyczne CLI stron internetowych](/pl/mod/cht.md): opakowania API dla github.com, cht.sh itd.
- [Narzędzia AI](/pl/mod/openai.md): CLI dla ChatGPT/Gemini/Jina.ai itd.

**Uwaga**: Powyższa obsługa jest obecnie w fazie beta.
:::
