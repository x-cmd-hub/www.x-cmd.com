---
url: /pl/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## Przegląd

xonsh to powłoka oparta na Pythonie, która pozwala mieszać polecenia Pythona i powłoki w jednym wierszu poleceń. Zestaw narzędzi x-cmd integruje się z xonsh, rozszerzając jego możliwości i wygodę pracy.

## Instalowanie x-cmd

::::ol
:::li Z użyciem curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li Z użyciem wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li Aktywowanie istniejącej instalacji x-cmd
Jeśli x-cmd jest już zainstalowane, ale polecenia nie są widoczne w xonsh:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## Zmiany wprowadzone przez `x onsh --setup` w .xonshrc

Uruchomienie `x onsh --setup` dodaje do `$HOME/.xonshrc` linię startową, która włącza moduł [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) przy starcie xonsh.

### Kod aktywujący

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- Kończy się znacznikiem komentarza `# boot up x-cmd.`
- Cel: zaimportować rozszerzone funkcje i dodać wpisy do PATH
- Strategia: minimalizować usuwanie kodu z .xonshrc, żeby nie zgubić konfiguracji użytkownika

:::tip Zalecenie dotyczące konfiguracji
Jeśli instalujesz przez x-cmd narzędzia wymagające aktywacji lub konfiguracji w .xonshrc (takie jak starship czy asdf), dodaj swój kod konfiguracyjny **po** kodzie aktywującym x-cmd.
:::

## FAQ

:::details Status wsparcia {open}
**Obsługiwane systemy i środowiska:** Linux, MacOS, WSL, Cygwin, MSYS2 (np. Gitbash)

**Narzędzia udostępniane przez x-cmd:**
- [Popularne wrappery poleceń](/pl/mod/zuz.md): cd, ip, ps, tar, apt, brew i inne — sprytniejsze niż wbudowane polecenia
- [Lekkie zarządzanie pakietami](/pl/pkg/.md): napisane w shell i awk, żeby szybko pozyskiwać popularne oprogramowanie
- [Praktyczne CLI stron internetowych](/pl/mod/cht.md): opakowania API dla github.com, cht.sh i innych
- [Narzędzia AI](/pl/mod/openai.md): CLI dla ChatGPT/Gemini/Jina.ai i innych

**Uwaga**: powyższe wsparcie jest obecnie w fazie beta.
:::

:::details Bieżące problemy {open}
1. **Problem z wywoływaniem poleceń @**

   W xonsh `@<nazwa>` jest interpretowane jako adnotacja. Gdy nie podano argumentów (na przykład `@gemini`), xonsh czeka na przekazanie funkcji z adnotacją. Możesz wpisać `;`, żeby tego uniknąć, na przykład `@gemini ;`.

2. **Problem z potokami**

   Gdy próbujesz opakować polecenia x w funkcje, żeby uzyskać dostęp do zmiennych środowiskowych xonsh, obsługa i wykrywanie potoków stają się kłopotliwe. Dlatego obecne polecenie x wyłącza zmienne środowiskowe i zamiast tego przekazuje dane przez pliki, żeby potoki działały poprawnie.
:::
