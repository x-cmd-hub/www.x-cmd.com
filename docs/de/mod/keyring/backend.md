---
url: /de/mod/keyring/backend.md
---
# x keyring backend

OS-Backend wechseln oder abfragen (keychain / secret_service / kwallet / windows / null)


::: tip
Priorität: Umgebungsvariable &gt; Marker-Datei &gt; OS-Erkennung (Darwin = keychain, Linux = secret_service, Windows = lokaler Credential Manager).
:::

::: tip
`windows`-Backend: speichert im Windows Credential Manager (`x keyring backend set windows`); der erste Aufruf hat etwa 1 s Kaltstart, für seltene Zugriffe in Ordnung.
:::

::: tip
`null` = keyring deaktivieren; nützlich für CI / Sandbox.
:::


## Beispiele

Verfügbare Backends auflisten

```sh
x keyring backend ls
```

Den aktiven Backend anzeigen

```sh
x keyring backend get
```

Auf secret_service festlegen

```sh
x keyring backend set secret_service
```

Auf Windows Credential Manager festlegen

```sh
x keyring backend set windows
```

Keychain vollständig deaktivieren (weist alle Vorgänge zurück)

```sh
x keyring backend set null
```

## Verwendung

```sh
x keyring backend
```