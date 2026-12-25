---
url: /pt-pt/mod/mac/name.md
---
# x mac name

Gerir nomes de dispositivos

## Exemplos

Obter as informações atuais do nome do dispositivo macOS

```sh
x mac name get
```

Definir o nome do dispositivo como "MyMac"

```sh
x mac name set MyMac
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | Obter as informações atuais do nome de host, incluindo Nome do Computador, Nome do Host e Nome do Host Local |
| [x mac name set](#x-mac-name-set) | Definir o nome do dispositivo macOS, aplicado ao Nome do Computador, Nome do Host, Nome do Host Local e Nome NetBIOS |


### x mac name get

Obter as informações atuais do nome de host, incluindo Nome do Computador, Nome do Host e Nome do Host Local


- **Utilização**:

```sh
x mac name get
```

### x mac name set

Definir o nome do dispositivo macOS, aplicado ao Nome do Computador, Nome do Host, Nome do Host Local e Nome NetBIOS


- **Utilização**:

```sh
x mac name set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O novo nome a ser definido |
