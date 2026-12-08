---
url: /pl/mod/pacman/proxy.md
---
# x pacman proxy

Wyświetl lub zmień bieżący proxy używany przez pacman

## Przykłady

Ustaw proxy używane przez pacman

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

Ustaw tymczasowy proxy ważny tylko dla bieżącej powłoki

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | Ustaw proxy używane przez pacman |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | Wyłącz proxy używane przez pacman |
| [x pacman proxy try](#x-pacman-proxy-try) | Ustaw proxy ważny tylko dla bieżącej powłoki |
| [x pacman proxy untry](#x-pacman-proxy-untry) | Wyłącz proxy ważny tylko dla bieżącej powłoki |
| [x pacman proxy run](#x-pacman-proxy-run) | Uruchom kod proxy |


### x pacman proxy use

Ustaw proxy używane przez pacman


- **Użycie**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

Wyłącz proxy używane przez pacman


- **Użycie**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

Ustaw proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

Wyłącz proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

Uruchom kod proxy


- **Użycie**:

```sh
x pacman proxy|--xproxy run
```