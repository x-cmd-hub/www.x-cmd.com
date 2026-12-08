---
url: /pl/mod/yum/proxy.md
---
# x yum proxy

Pokaż lub zmień bieżący serwer proxy używany przez yum

## Przykłady

Ustaw serwer proxy używany przez yum

```sh
x yum proxy use http://127.0.0.1:8234
```

Ustaw tymczasowy serwer proxy ważny tylko dla bieżącej powłoki

```sh
x yum proxy try http://127.0.0.1:8234
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | Ustaw serwer proxy używany przez yum |
| [x yum proxy unuse](#x-yum-proxy-unuse) | Usuń serwer proxy używany przez yum |
| [x yum proxy try](#x-yum-proxy-try) | Ustaw serwer proxy ważny tylko dla bieżącej powłoki |
| [x yum proxy untry](#x-yum-proxy-untry) | Usuń serwer proxy ważny tylko dla bieżącej powłoki |
| [x yum proxy run](#x-yum-proxy-run) | Uruchom kod proxy |


### x yum proxy use

Ustaw serwer proxy używany przez yum


- **Użycie**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

Usuń serwer proxy używany przez yum


- **Użycie**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

Ustaw serwer proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

Usuń serwer proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

Uruchom kod proxy


- **Użycie**:

```sh
x yum proxy|--xproxy run
```