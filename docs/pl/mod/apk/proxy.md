---
url: /pl/mod/apk/proxy.md
---
# x apk proxy

Wyświetl lub zmień bieżący proxy używany przez apk

## Przykłady

Ustaw proxy używane przez apk

```sh
x apk proxy use http://127.0.0.1:8234
```

Ustaw tymczasowy proxy ważny tylko dla bieżącej powłoki (wyższy priorytet niż use)

```sh
x apk proxy try http://127.0.0.1:8234
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | Ustaw proxy używane przez apk |
| [x apk proxy unuse](#x-apk-proxy-unuse) | Wyłącz proxy używane przez apk |
| [x apk proxy try](#x-apk-proxy-try) | Ustaw proxy ważny tylko dla bieżącej powłoki |
| [x apk proxy untry](#x-apk-proxy-untry) | Wyłącz proxy ważny tylko dla bieżącej powłoki |
| [x apk proxy run](#x-apk-proxy-run) | Uruchom kod proxy |


### x apk proxy use

Ustaw proxy używane przez apk


- **Użycie**:

```sh
x apk proxy use
```

### x apk proxy unuse

Wyłącz proxy używane przez apk


- **Użycie**:

```sh
x apk proxy unuse
```

### x apk proxy try

Ustaw proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x apk proxy try
```

### x apk proxy untry

Wyłącz proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x apk proxy untry
```

### x apk proxy run

Uruchom kod proxy


- **Użycie**:

```sh
x apk proxy run
```