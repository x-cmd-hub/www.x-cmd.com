---
url: /pl/mod/apt/proxy.md
---
# x apt proxy

Pokaż lub zmień bieżący proxy używany przez apt

## Przykłady

Ustaw proxy używane przez apt

```sh
x apt proxy use http://127.0.0.1:8234
```

Ustaw tymczasowy proxy ważny tylko w bieżącej powłoce

```sh
x apt proxy try http://127.0.0.1:8234
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | Ustaw proxy używane przez apt |
| [x apt proxy unuse](#x-apt-proxy-unuse) | Usuń proxy używane przez apt |
| [x apt proxy try](#x-apt-proxy-try) | Ustaw proxy ważne tylko w bieżącej powłoce |
| [x apt proxy untry](#x-apt-proxy-untry) | Usuń proxy ważne tylko w bieżącej powłoce |
| [x apt proxy run](#x-apt-proxy-run) | Uruchom kod proxy |


### x apt proxy use

Ustaw proxy używane przez apt


- **Użycie**:

```sh
x apt proxy use
```

### x apt proxy unuse

Usuń proxy używane przez apt


- **Użycie**:

```sh
x apt proxy unuse
```

### x apt proxy try

Ustaw proxy ważne tylko w bieżącej powłoce


- **Użycie**:

```sh
x apt proxy try
```

### x apt proxy untry

Usuń proxy ważne tylko w bieżącej powłoce


- **Użycie**:

```sh
x apt proxy untry
```

### x apt proxy run

Uruchom kod proxy


- **Użycie**:

```sh
x apt proxy run
```