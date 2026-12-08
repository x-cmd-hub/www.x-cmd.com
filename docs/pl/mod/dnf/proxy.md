---
url: /pl/mod/dnf/proxy.md
---
# x dnf proxy

Wyświetl lub zmień bieżący proxy używany przez dnf

## Przykłady

Ustaw proxy używane przez dnf

```sh
x dnf proxy use http://127.0.0.1:8234
```

Ustaw tymczasowy proxy ważny tylko dla bieżącej powłoki (ma wyższy priorytet niż use)

```sh
x dnf proxy try http://127.0.0.1:8234
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | Ustaw proxy używane przez dnf |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | Usuń proxy używane przez dnf |
| [x dnf proxy try](#x-dnf-proxy-try) | Ustaw proxy ważny tylko dla bieżącej powłoki |
| [x dnf proxy untry](#x-dnf-proxy-untry) | Usuń proxy ważny tylko dla bieżącej powłoki |
| [x dnf proxy run](#x-dnf-proxy-run) | Uruchom kod proxy |


### x dnf proxy use

Ustaw proxy używane przez dnf


- **Użycie**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

Usuń proxy używane przez dnf


- **Użycie**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

Ustaw proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x dnf proxy try
```

### x dnf proxy untry

Usuń proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x dnf proxy untry
```

### x dnf proxy run

Uruchom kod proxy


- **Użycie**:

```sh
x dnf proxy run
```