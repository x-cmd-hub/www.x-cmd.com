---
url: /pl/mod/keyring/backend.md
---
# x keyring backend

Przełącz lub odczytaj backend systemu (keychain / secret_service / kwallet / windows / null)


::: tip
Priorytet: zmienna środowiskowa &gt; plik znacznika &gt; automatyczne wykrywanie systemu (Darwin = keychain, Linux = secret_service, Windows = lokalny Credential Manager).
:::

::: tip
Backend `windows`: przechowuje w Windows Credential Manager (`x keyring backend set windows`); pierwsze wywołanie ma ok. 1 s zimnego startu, co jest w porządku przy rzadszym dostępie.
:::

::: tip
`null` = wyłączyć pęk kluczy; przydatne w CI / piaskownicy.
:::


## Przykłady

Wypisz dostępne backendy

```sh
x keyring backend ls
```

Pokaż aktywny backend

```sh
x keyring backend get
```

Przypnij do secret_service

```sh
x keyring backend set secret_service
```

Przypnij do Windows Credential Manager

```sh
x keyring backend set windows
```

Całkowicie wyłączyć pęk kluczy (odrzuca wszystkie operacje)

```sh
x keyring backend set null
```

## Użycie

```sh
x keyring backend
```