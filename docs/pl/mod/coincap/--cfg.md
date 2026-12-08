---
url: /pl/mod/coincap/--cfg.md
---
# x coincap --cfg

Zarządzaj elementami konfiguracji, takimi jak apikey itp.


::: info
- apikey: ustaw klucz API dla CoinCap
- proxy: ustaw proxy sieciowe dla żądań API
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | Wyświetl elementy konfiguracji |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | ustaw proxy |
| [x coincap --cfg set](#x-coincap-cfg-set) | Ustaw konfigurację CoinCap |


### x coincap --cfg cat

Wyświetl elementy konfiguracji


- **Użycie**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

apikey


- **Użycie**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

ustaw proxy


- **Użycie**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

Ustaw konfigurację CoinCap


- **Użycie**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | konfiguracja proxy |


### x coincap --cfg set apikey=

apikey


- **Użycie**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

konfiguracja proxy


- **Użycie**:

```sh
x coincap --cfg set proxy=
```