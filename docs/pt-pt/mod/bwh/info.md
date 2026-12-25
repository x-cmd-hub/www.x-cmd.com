---
url: /pt-pt/mod/bwh/info.md
---
# x bwh info

Mostrar informações detalhadas sobre o teu VPS.

## Exemplos

Obter informações do VPS e imprimir no terminal

```sh
x bwh info get
```

Ver informações do VPS em execução

```sh
x bwh info live
```

Obter informações sobre o sistema VPS atualmente em uso e opcionalmente instalado

```sh
x bwh info availableos
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | Obter informações do VPS |
| [x bwh info live](#x-bwh-info-live) | Ver informações do VPS em execução |
| [x bwh info availableos](#x-bwh-info-availableos) | Obter informações sobre os sistemas VPS instalados e disponíveis |
| [x bwh info auditlog](#x-bwh-info-auditlog) | Devolve um array com o log de auditoria detalhado apresentado em Audit Log no KiwiVM. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | Quando fazes muitas chamadas de API em pouco tempo, a API do KiwiVM pode começar a descartar os teus pedidos durante alguns minutos. Esta chamada permite monitorizar esse aspeto. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | Devolve uma matriz bidimensional com as estatísticas de utilização detalhadas apresentadas em Detailed Statistics no KiwiVM. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | Obter informações relacionadas com suspensões de serviço. |
| [x bwh info brief](#x-bwh-info-brief) | relatório breve da utilização de dados e da próxima reposição |


### x bwh info get

Obter informações do VPS


- **Utilização**:

```sh
x bwh info get
```

### x bwh info live

Ver informações do VPS em execução


- **Utilização**:

```sh
x bwh info live
```

### x bwh info availableos

Obter informações sobre os sistemas VPS instalados e disponíveis


- **Utilização**:

```sh
x bwh info availableos
```

### x bwh info auditlog

Devolve um array com o log de auditoria detalhado apresentado em Audit Log no KiwiVM.


- **Utilização**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

Quando fazes muitas chamadas de API em pouco tempo, a API do KiwiVM pode começar a descartar os teus pedidos durante alguns minutos. Esta chamada permite monitorizar esse aspeto.


- **Utilização**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

Devolve uma matriz bidimensional com as estatísticas de utilização detalhadas apresentadas em Detailed Statistics no KiwiVM.


- **Utilização**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

Obter informações relacionadas com suspensões de serviço.


- **Utilização**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

relatório breve da utilização de dados e da próxima reposição


- **Utilização**:

```sh
x bwh info brief
```